# Ship Batch Plan

**GitHub Issue**: https://github.com/madesroches/dev-skills/issues/32

## Overview
Add a `/ship-batch` skill that runs `dev-skills:ship-auto` over a queue of issues one at a time,
handling only what happens between issues: syncing the base branch, a disk-space guard, an optional
merge queue, and one combined report. Alongside it, fix what a manual five-issue run exposed in the
existing skills: `ship-issue`'s AFK mode never says it must not merge, six skills hardcode `/tmp` for
scratch files, and a review run that cannot start verification subagents degrades silently.

## Current State
- `skills/ship-auto/SKILL.md` is a 15-line wrapper: it invokes `dev-skills:ship-issue` with
  `— AFK mode` and relays the summary. `ship-issue`'s `## AFK mode` (`skills/ship-issue/SKILL.md:253`)
  covers one issue: preflight defaults, autonomous loops, `pr` in AFK mode, then `babysit-pr`. It
  creates the feature branch off `<base>` (Phase 0 step 5) but never syncs `<base>` with the remote,
  and it says nothing about merging. `babysit-pr`'s Notes say it does not merge
  (`skills/babysit-pr/SKILL.md`, "Only the PR's own CI").
- `babysit-pr` already rebases a `BEHIND`/`DIRTY` PR onto its base with a `{{coding}}` conflict
  resolver that keeps the intent of both sides, pushes with `--force-with-lease`, and waits for CI
  (Phase 1 step 3). It requires the local checkout to be the PR branch with a clean tree (Phase 0
  step 3).
- `triage-issues` labels issues `bot-ready` by default; `gh issue list --label <name>` lists them.
- Scratch paths are minted with `` !`mktemp -u /tmp/<name>.XXXXXX` `` in `babysit-pr:47`, `pr:153`,
  `branch-review-loop:91`, `design-review-loop:82`, `implement:58`, `ship-issue:160`; the prose
  around three of them (`branch-review-loop:89`, `design-review-loop:80`, `implement:57`) says
  "under `/tmp`".
- `branch-review` and `design-review` Phase 3 verify candidates with parallel `Explore` agents via
  `Task`; neither says what to do when `Task` is unavailable, so a run inside a subagent verifies
  in-line without saying so (observed in the manual run).
- `scripts/validate.py` checks 1–7 (frontmatter, version/CHANGELOG, manifests, README/CLAUDE.md
  coverage, tool declarations, qualified invocations, model tiers); `scripts/test_validate.py`
  unit-tests `check_model_tiers`. Plugin version is `1.38.0`; CLAUDE.md says "fourteen" skills.

## Design

### `/ship-batch` — `skills/ship-batch/SKILL.md`

Frontmatter:
- `argument-hint: "<issue ...> | label NAME [— merge] [— merge-pr N ...] [— cleanup \"<cmd>\"] [— prune branches] [— file follow-ups] [— push]"`
- `allowed-tools: Skill, AskUserQuestion, Bash(git *), Bash(gh *), Bash(df *), Bash(mktemp *), Bash(sleep *), Read, Write`

It prompts only at launch (the batch-settings dialog in Phase 0, plus any permission approval for saving those settings), and never again during the batch. It uses no model-tier placeholder (it spawns no agents of its own), so it carries
no tier declaration.

**Arguments.**
- Issue numbers/URLs, in order; or `label NAME` — every open issue with that label, oldest first
  (`gh issue list --state open --label NAME --search "sort:created-asc" --json number,title,url,closedByPullRequestsReferences --limit 200`).
- `merge` — after each shipped PR, merge it before starting the next issue. Pre-selects the merge option in the launch dialog.
- `merge-pr N` (repeatable) — existing PRs to merge at the first merge-queue drain.
- `cleanup "<cmd>"` — a command it may run when disk is low (pre-selects it in the launch dialog). It runs through the normal permission
  layer; the skill tells the user up front that an unattended run needs it pre-allowed.
- `prune branches` — delete local branches of PRs confirmed `MERGED`.
- `file follow-ups` — open the follow-ups (defined in Phase 1 step 6) as new issues.
- A push instruction is passed through to every `ship-auto` call unchanged (same reminder rule as
  `ship-issue`'s Autonomous push section).

**How each issue runs.** Option (a) from the issue: `dev-skills:ship-auto` is invoked via the `Skill`
tool in the main session, one issue after another. The
cost is context growth; the skill keeps only a fixed per-issue record (below) and tells the user to
keep batches short (it warns above 10 issues, without stopping).

**Process.**
- *Phase 0 — preflight.* Resolve `<base>` exactly as `ship-issue` Phase 0 step 3. **Batch settings:**
  read saved settings from the per-repo, untracked file
  `$(git rev-parse --path-format=absolute --git-common-dir)/dev-skills/ship-batch.json` (keys `merge`: `none`|`each`,
  `cleanup`: command string or null); a missing or unparseable file means no saved defaults. Ask one
  `AskUserQuestion` with two questions: *Merges* (options: no merging; merge each shipped PR once CI
  passes — the remembered choice listed first and labeled as the saved default) and *Cleanup command*
  (options: the remembered or passed command when one exists, labeled saved default; "No cleanup command"; and, when no command is saved or passed, "Enter a command" — its description tells the user to type the command as their own free-text answer — so there are always at least 2 options). Choosing "Enter a command" without typing a command means "No cleanup command" (saved as `cleanup: null`); the skill never asks a second time. Command-line `merge` / `cleanup "<cmd>"` pre-select
  the matching option instead of the saved value, but the dialog still runs. `merge-pr N` stays
  argument-only. After the answers, resolve the settings path with that `git rev-parse` call via Bash (Write does not expand `$(...)`) and write the chosen values back with Write; a write under `.git/` may cost a permission approval at launch. The answers replace the flags for the rest of
  the run. Require a clean
  tree (`git status --short`); if dirty, stop — a batch never stashes the user's own WIP. Check disk
  (below); resolve the queue (issue list or label query; an empty queue stops), skipping and reporting each issue that has an open linked PR (`closedByPullRequestsReferences`, from the label query or `gh issue view <n> --json closedByPullRequestsReferences`, as `triage-issues` does). For each `merge-pr N`,
  `gh pr view N --json state,headRefName,url`; a non-`OPEN` one is recorded and dropped. Print the
  queue, the flags, the cleanup pre-allow note if a cleanup command was chosen in the batch-settings dialog, and the push reminder if no
  push instruction was given. Mint `<body path>` with `` !`mktemp -u -t ship-batch-body.XXXXXX` ``
  and `<title path>` with the same pattern (`ship-batch-title.XXXXXX`) (both used only by `file follow-ups`).
- *Disk check* (Phase 0 and before every issue): `df -Pk .`, read the use% and available KB. Low
  means use ≥ 90% or available < 10 GiB. When low: if `cleanup` was given and not yet run for this
  check, run it once and re-check; if still low (or no `cleanup`), stop the batch with outcome
  **low disk**, reporting the numbers. Running the cleanup is recorded in the report.
- *Phase 1 — per issue*, in order:
  1. **Clean tree.** If the tree is dirty (a previous run left changes), `git stash push -u -m
     "ship-batch: left after #<prev>"` and record the stash name. This runs before every
     `gh pr checkout`, every `babysit-pr` call (which requires a clean tree), every sync, and the Phase 2 `prune branches` checkout of `<base>`.
  2. **Merge-queue drain** (only with `merge`/`merge-pr`): see below.
  3. **Disk check.**
  4. **Sync.** `git checkout <base>`,
     `git fetch origin <base>`, `git merge --ff-only origin/<base>`. If the fast-forward fails
     (local `<base>` diverged), stop the batch — never reset the user's `<base>`.
  5. **Ship.** Invoke `dev-skills:ship-auto` via the `Skill` tool with `<issue>` plus any push
     instruction.
  6. **Record**, from `ship-auto`'s final summary: issue, PR URL (or the phase it stopped at and
     why), `babysit-pr`'s CI outcome, the **Decisions taken** list, any in-line-verification note
     (fix 3) in `ship-auto`'s summary, and the follow-ups: the entries in
     `ship-auto`'s **Decisions taken** list that report a finding left unfixed or an escalated item.
     Excluded: `AFK:` lines, `Implementation:` lines, preflight defaults, `pr` defaults, and
     findings a finalize pass closed.
     A stopped issue is recorded and the batch moves on. With `merge`, an opened PR joins the merge
     queue.
  7. **Continue.** After recording each issue (and after each merge-queue drain), go straight on to
     the next issue or Phase 2 **in the same turn** — a `ship-auto` final summary is a record to keep,
     never a reason to stop or wait.
- *Merge queue.* Drained before each issue's sync and once after the last issue. For each queued PR,
  in order:
  1. Clean-tree stash (step 1 above, recorded like the others), then `gh pr checkout <N>`; invoke `dev-skills:babysit-pr` via the `Skill` tool with the PR URL — it
     rebases onto the moved base (its resolver handles conflicts) and waits for CI.
  2. If babysit's outcome is **green**, read `gh pr view <N> --json state,mergeStateStatus`; while
     `mergeStateStatus` is `UNKNOWN`, re-read it up to 5 times, pausing with a separate `sleep 10` call between `gh pr view` reads. If it then reads
     `BEHIND`/`DIRTY`, run `babysit-pr` once more and re-check. Merge only when `state` is `OPEN`
     and `mergeStateStatus` is `CLEAN`: `gh pr merge <N> --squash`. Otherwise leave the PR open and record why (babysit outcome or merge state). A PR that did not
     merge is not retried in a later drain.
  3. Record the merge state. Never `--admin`, never `--auto`, never `--delete-branch` (pruning is
     the opt-in below).
- *Phase 2 — wrap-up.*
  - `prune branches`: for each PR this batch shipped or merged, if `gh pr view <N> --json state,headRefName,headRefOid` is
    `MERGED` and `git rev-parse <headRefName>` equals `headRefOid`, `git branch -D <headRefName>`
    (squash merges defeat `-d`), after checking out `<base>`. Any other state, or a differing
    local tip, keeps the branch and lists it as a leftover.
  - `file follow-ups`: for each recorded follow-up, write the item's summary line to `<title path>`
    and a body (follow-up text plus "Raised while shipping #<issue> in <PR URL>") to `<body path>`
    with Write, and run `gh api repos/{owner}/{repo}/issues -F title=@<title path> -F body=@<body path>`
    (the title never goes on the command line: summaries can contain backticks/`$`). Without the flag, follow-ups are
    only listed.
- *Phase 3 — report.* One table: issue | PR | CI | merge state (`merged`, `open: <why>`, `—` when
  merging was not requested, `not shipped: <phase/why>`). Below it: any in-line-verification notes, by PR; each run's **Decisions taken**,
  grouped by PR; then leftovers — PRs still open, local branches left behind (`git branch` entries
  for this batch's PRs not pruned), stashes the batch made, follow-ups (with issue URLs if filed),
  cleanup runs, and the stop reason if the batch ended early. The report is also emitted when the
  batch stops early.

### Fixes to existing skills

1. **Never merge (ship-issue AFK mode).** Add an item to `ship-issue`'s `## AFK mode`: the chain
   never merges a PR, enables auto-merge, or approves one; merging happens only when the user asks,
   and in this plugin only through `ship-batch`'s `merge`/`merge-pr`. One sentence, no new mechanics.
2. **`$TMPDIR`.** Change each of the six `mktemp -u /tmp/<name>.XXXXXX` lines to
   `mktemp -u -t <name>.XXXXXX` (honours `$TMPDIR`, falls back to `/tmp`), and the three prose mentions of "under `/tmp`" to
   "in the temp directory". The `Bash(mktemp *)` allowlist entries still match.
3. **Say when verification ran without subagents.** In `branch-review` and `design-review` Phase 3,
   one sentence: if the `Task` tool is unavailable, verify each candidate yourself against the same
   checklist and end the Phase 4 report with the line `Verification ran in-line: no subagents
   available.` This leaves the Phase 4 contract and the loops' `FINAL REPORT` first line untouched.
   Both loops' reviewer prompts (identical wording) fix the clean report as `FINAL REPORT` +
   `NO ISSUES`; they say the in-line line follows `NO ISSUES` when it applies.
   Both loop skills (kept mirrored, identical wording) state in their final summary when any
   round's `FINAL REPORT` ended with that line, and `ship-issue`'s Phase 5 summary repeats that
   note.
4. **CHANGELOG conflicts.** In `babysit-pr`'s conflict-resolver paragraph, one sentence: two entries
   added under the same changelog heading are both kept (the common case when queued PRs merge).
5. **Guard the `/tmp` fix.** Add validate.py check 8: a `mktemp` invocation in a skill body whose
   template starts with a literal `/tmp/` (bare or quoted) is rejected. Implemented as a pure function
   `check_tmp_paths(rel, text)` (same shape as `check_model_tiers`) so it is unit-testable.

## Implementation Steps
1. `scripts/validate.py`: add `check_tmp_paths` (regex `mktemp[^\n`]*[\s"']/tmp/`), call it from
   `check_skills`, document it as check 8 in the module docstring.
2. `scripts/test_validate.py`: tests for `check_tmp_paths` — hardcoded `/tmp/` (bare and quoted, `"/tmp/x.XXXXXX"`) fails with the line
   number; `mktemp -u -t x.XXXXXX` passes; prose mentioning `/tmp` without `mktemp` passes.
3. The six skills: apply fix 2 (`babysit-pr`, `pr`, `branch-review-loop`, `design-review-loop`,
   `implement`, `ship-issue`). Run validate.py: check 8 must now pass.
4. `skills/ship-issue/SKILL.md`: fix 1 (new AFK-mode item; renumber nothing that other items
   reference — append it as item 8).
5. `skills/branch-review/SKILL.md`, `skills/design-review/SKILL.md`,
   `skills/branch-review-loop/SKILL.md`, `skills/design-review-loop/SKILL.md`,
   `skills/ship-issue/SKILL.md`: fix 3.
6. `skills/babysit-pr/SKILL.md`: fix 4.
7. Create `skills/ship-batch/SKILL.md` per Design.
8. `README.md`: add the `/ship-batch` table row after `/ship-auto`, and mention it in "How the
   skills compose" as a thin orchestrator over `/ship-auto`.
9. `CLAUDE.md`: "fourteen" → "fifteen", add `/ship-batch` to the list, add the architecture-tree
   line, and a Key Conventions bullet: `ship-batch` runs `ship-auto` in the main session per issue
   (option (a)), only it merges, and only on `merge`/`merge-pr`. Mention check 8 in the
   `validate.py` sentence, and in the `babysit-pr` bullet add "and by ship-batch's merge queue"
   after "ship-issue's AFK mode after pr".
10. `.claude-plugin/plugin.json` → `1.39.0`, description adds "ship-batch queues";
    `.claude-plugin/marketplace.json` description identical.
11. `CHANGELOG.md`: `## [1.39.0] - <date>` entry.
12. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify
- `skills/ship-batch/SKILL.md` (new)
- `skills/ship-issue/SKILL.md`, `skills/babysit-pr/SKILL.md`, `skills/pr/SKILL.md`,
  `skills/branch-review-loop/SKILL.md`, `skills/design-review-loop/SKILL.md`,
  `skills/implement/SKILL.md`, `skills/branch-review/SKILL.md`, `skills/design-review/SKILL.md`
- `scripts/validate.py`, `scripts/test_validate.py`
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `.claude-plugin/plugin.json`,
  `.claude-plugin/marketplace.json`

## Trade-offs
- **(a) main-session `Skill` calls vs. (b) one agent per issue.** (a) adds no extra level of
  nesting, so stages run where the main session's fan-out is available; (b) bounds context but silently loses fan-out wherever an agent cannot start
  subagents — exactly the degradation the manual run hit. Context growth is visible and bounded by
  batch length; lost verification is not.
- **Drain the queue before each issue vs. right after each ship.** Draining before the sync means
  the next issue branches off a base that already contains the merged work, and `merge-pr` PRs use
  the same path with no special case.
- **Stop on dirty tree at preflight, stash between issues.** The user's own WIP is never touched;
  leftovers from a run the batch itself started are set aside and reported.

## Decisions
- Launch dialog for merges and cleanup, remembered per repo as defaults and re-acknowledged each launch (user call).
- AFK: settings file stays under `.git/` (untracked, per repo); its path is resolved via Bash before Write, and saving may cost a permission approval at launch.
- AFK: queue resolution skips and reports issues that already have an open linked PR, instead of re-shipping them.
- Option (a) is the default and only mode; no per-issue-agent mode is offered.
- 2026-12-15: superseded by issue #34 — per-issue agent mode is the default where a probe shows agents can start subagents; option (a) remains the fallback.
- Disk threshold is fixed (≥ 90% used or < 10 GiB free), not configurable — one less flag.
- The CHANGELOG keep-both note goes in `babysit-pr`'s resolver only, since `ship-batch` merges only
  through `babysit-pr`.

## Documentation
README skill table and compose paragraph; CLAUDE.md skill count, list, architecture tree, a
conventions bullet, and the validate.py sentence; CHANGELOG.

## Testing Strategy
- `scripts/test_validate.py`: unit tests for the new `check_tmp_paths` (cases in step 2).
- `scripts/validate.py` (run in CI) covers the new skill's frontmatter, `Skill` in `allowed-tools`,
  qualified invocations of `dev-skills:ship-auto`/`dev-skills:babysit-pr`, README/CLAUDE.md
  coverage, version ↔ CHANGELOG, manifest sync, and now no hardcoded `/tmp`.
- The skill bodies themselves are prompt text with no callable logic.

## Manual Verification
The batch orchestration runs real `gh`/`git` against a live repo and a model; a failure (wrong
order, missed merge, wrong report) is visible in the run's report and the repo, not silent.
1. In a scratch repo with CI and two small labeled issues, run
   `/dev-skills:ship-batch label bot-ready — merge — prune branches — push`. Expected: two PRs, the
   first merged before the second issue's branch is created (`git log origin/main` shows it before
   the second branch's base), both local branches deleted, report table shows `merged` for both.
2. Run `/dev-skills:ship-batch <n1> <n2>` without flags. Expected: two open PRs, merge column `—`,
   no merges, branches kept and listed as leftovers.
3. Launch `/dev-skills:ship-batch` twice. Expected: the second launch's dialog lists the first
   launch's answers as defaults, and `$(git rev-parse --path-format=absolute --git-common-dir)/dev-skills/ship-batch.json`
   holds them.
