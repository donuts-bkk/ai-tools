---
name: review-until-clean
description: Runs the diff-reviewer subagent (Opus, high effort) on the current uncommitted change, a commit or commit range, or a GitLab MR / GitHub PR; fixes Critical and High findings and re-reviews (resuming the same subagent) until clean or 5 reviews.
argument-hint: "[<commit> | <A>..<B> | !<MR> | <MR URL> | #<PR> | <PR URL>]"
disable-model-invocation: true
allowed-tools: Agent, SendMessage, Bash(git diff *), Bash(git status *), Bash(git ls-files *), Bash(git rev-parse *), Bash(git log *), Bash(git merge-base *), Bash(git cat-file *), Bash(git fetch *), Bash(glab mr view *), Bash(gh pr view *)
---

## Change overview
!`git rev-parse --show-toplevel`
!`git status --short --branch`

Target argument: `$ARGUMENTS`

## Instructions
Talk to the user in Thai (ภาษาไทย): progress notes, stop messages, the
Final report and any escalation question. Keep code, paths, commands,
finding IDs and severity names as they are.

Blocking findings = Critical and High. Medium and Low never block and are
never fixed inside this loop.

The review is only valid for the repo path shown above, in its current
state. It must be the checkout the user will commit from: if the change was
developed elsewhere (another worktree, sandbox or copy), tell the user to move
it first and rerun this skill there, then stop. Any code change after the
last review, including moving or copying files, invalidates a PASS and needs
another review round.

Never commit, push, amend, rebase, checkout, stash or reset. Fixes always stay
uncommitted for the user to commit.

### 0. Preconditions
- The header line says "No commits yet" → tell the user the repo has no
  commits and stop.

### 1. Resolve the target
Decide the target from the argument above, then set `TARGET`, `MODE` and,
for commit/MR targets, `BASE` and `HEAD_SHA` (full SHAs from
`git rev-parse`).

- **Empty** → `TARGET = uncommitted`, `MODE = fix`. If there are no file
  lines below the `##` header, say there is nothing to review and stop.
- **`<A>..<B>` or `<A>...<B>`** → `BASE = git merge-base A B`,
  `HEAD_SHA = B`.
- **A single commit-ish** (SHA, branch, tag, `HEAD~2`) that
  `git rev-parse --verify <arg>^{commit}` accepts → `HEAD_SHA = <arg>`,
  `BASE = <arg>^` (first parent). For a root commit use the empty tree
  `4b825dc642cb6eb9a060e54bf8d69288fbee4904` as `BASE`.
- **GitLab MR**: `!123`, `mr 123`, or a URL containing `/-/merge_requests/`
  → `glab mr view <id or URL> -F json`. `HEAD_SHA = diff_refs.head_sha`
  (or `sha`), `BASE = diff_refs.base_sha`, and note `source_branch`,
  `target_branch`, `title`.
- **GitHub PR**: `#123` or a URL containing `/pull/` →
  `gh pr view <id or URL> --json headRefOid,baseRefOid,headRefName,baseRefName,title`.
  `HEAD_SHA = headRefOid`, `BASE = git merge-base baseRefOid headRefOid`.
- Anything else, or a bare number that is not a valid commit → ask the user
  what they meant and stop.

For MR/PR targets, if `git cat-file -e <sha>^{commit}` fails for `HEAD_SHA`
or `BASE`, run `git fetch origin <target_branch> <source_branch>` once and
check again; if still missing, tell the user and stop. If `glab`/`gh` fails
(not installed, not logged in, wrong remote), report the error and stop.

Then pick `MODE` for commit/MR targets:
- `MODE = fix` when `git rev-parse HEAD` equals `HEAD_SHA` **and**
  `git status --porcelain` is empty (no tracked or untracked changes). For an
  MR/PR, the current branch must also be the source branch. Fixes are made on
  top of `HEAD_SHA` as uncommitted changes.
- Otherwise `MODE = review-only`. Tell the user why (not checked out at
  `HEAD_SHA`, or working tree not clean) and how to get fix mode: check out
  the commit or branch (for an MR `glab mr checkout <id>`, for a PR
  `gh pr checkout <id>`), commit or stash local changes, then rerun.

Show the user one line before reviewing: target, `BASE..HEAD_SHA` (short
SHAs), number of commits (`git log --oneline BASE..HEAD_SHA`), and `MODE`.

### 2. Reviewer scope
Build `SCOPE` for the reviewer prompt:
- `uncommitted` → "Scope: uncommitted. Review the current uncommitted
  change, tracked and untracked files."
- commit/MR, `MODE = fix` → "Scope: base=<BASE>. Review everything from
  <BASE> to the working tree: the commits <BASE>..<HEAD_SHA> plus any
  uncommitted fixes on top (`git diff <BASE>` plus untracked files).
  Target: <commit range | MR !id / PR #id: title>."
- commit/MR, `MODE = review-only` → "Scope: base=<BASE> head=<HEAD_SHA>.
  Review `git diff <BASE> <HEAD_SHA>` only. The working tree is NOT at
  <HEAD_SHA>: read code with `git show <HEAD_SHA>:<path>` and
  `git grep <pattern> <HEAD_SHA>`, never from the working tree. Target:
  <...>."

### 3. Review loop
1. Set `max_reviews = 5` (`1` when `MODE = review-only`), `review = 1`.
   Keep a ledger of every finding ID and its status across rounds.
2. Spawn the reviewer: Agent tool, `subagent_type: dev-tools:diff-reviewer`,
   `run_in_background: false`, prompt:
   "<SCOPE> Use your strict output format and end with the VERDICT line."
   Record the returned agentId; every later round resumes this agentId.
   Do not pass a `model` override.
3. Read the report and update the ledger.
   - `VERDICT: PASS` → go to Final.
   - No VERDICT line → SendMessage to the agentId asking it to reissue the
     report in its required format. This does not count as a review.
   - `MODE = review-only` → go to Final. Do not change any code.
   - `review == max_reviews` → go to Final (escalate). Do not change code
     after this point without another review.
   - Any blocking ID marked NOT FIXED in two consecutive reviews → go to
     Final (escalate).
4. For each open blocking finding: fix it in the working tree, or if you
   believe it is a false positive, leave the code unchanged and write a
   rebuttal with evidence (file:line, test output, spec). Never delete or
   skip tests, weaken assertions, or suppress lint/type errors to clear a
   finding.
5. Run the project's tests, build, and lint for the touched area. Fix any
   failures before re-review.
6. `review += 1`. SendMessage to the agentId:
   "Re-review round {review}. <SCOPE> Changes: C1 → <what changed,
   file:line>; H1 → rebuttal: <evidence>. Open IDs: <list from ledger>.
   Re-collect the change yourself for this scope; do not trust this
   description. Verify each prior finding, then re-scan the whole change for
   new issues including regressions from these fixes. End with the VERDICT
   line."
   Do not paste the diff. Wait for the reviewer's result before continuing
   (it may arrive as a notification). Then go to step 3.

Never skip the reviewer step to save time.

## Final
Report:
- the repo path that was reviewed, the target (uncommitted / commit range /
  MR / PR with id and title), `BASE..HEAD_SHA` and `MODE`
- reviews used
- every Critical and High ID and its outcome (fixed / retracted / open)
- Medium and Low findings from the latest review (list them; do not fix them)
- verification commands run and their results
- for a commit/MR target in fix mode with fixes made: say the fixes are
  uncommitted on top of `HEAD_SHA`, and that the user must commit them (and,
  for an MR/PR, push) for them to reach the MR/PR

If escalated, or `MODE = review-only` with open Critical or High findings,
list each open Critical and High finding with the reviewer's evidence and
your position, then ask the user how to proceed. Never report the change as
clean while any Critical or High finding is open.
