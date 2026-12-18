---
name: ship-batch
description: Run ship-auto over a queue of GitHub issues one at a time, syncing the base branch between them, optionally merging each PR, and report everything at the end
argument-hint: "<issue ...> | label NAME [— merge] [— merge-pr N ...] [— cleanup \"<cmd>\"] [— prune branches] [— file follow-ups] [— push] [— per-issue agents | — in-session]"
allowed-tools: Skill, Task, AskUserQuestion, Bash(git *), Bash(gh *), Bash(df *), Bash(mktemp *), Bash(sleep *), Read, Write
---

# Ship Batch — A Queue of Issues, One at a Time

Run `dev-skills:ship-auto` over the issues in `$ARGUMENTS`, one after another, and handle only what
happens *between* issues: syncing the base branch, a disk-space guard, an optional merge queue, and
one combined report. All per-issue behavior lives in `ship-auto` and the skills it chains.

It prompts only at launch (the batch-settings dialog in Phase 0, plus any permission approval for
saving those settings), and never again during the batch.

Each issue runs in one of two modes, picked at launch (Phase 0 step 3):

- **per-issue agents** — one agent per issue invokes `dev-skills:ship-auto` via the `Skill` tool and
  returns its final summary, so this session holds only per-issue summaries and earlier issues'
  research never leaks into later ones. Used only where a subagent can both start subagents and
  invoke skills.
- **in-session** — `dev-skills:ship-auto` is invoked via the `Skill` tool **in this session**, so the
  stages keep the main session's ability to start subagents. The cost is context growth: keep only
  the fixed per-issue record below, and warn the user (without stopping) when the queue exceeds 10
  issues that short batches work best.

## Arguments

- Issue numbers/URLs, in order; or `label NAME` — every open issue with that label, oldest first
  (`gh issue list --state open --label NAME --search "sort:created-asc" --json number,title,url,closedByPullRequestsReferences --limit 200`).
- `merge` — after each shipped PR, merge it before starting the next issue. Pre-selects the Merge
  option in the launch dialog.
- `merge-pr N` (repeatable) — existing PRs to merge at the first merge-queue drain. Pre-selects the
  Merge option too, and merges only when Merge is picked (its description names these PRs); under
  `No merging` each is recorded `open: no merging chosen`.
- `cleanup "<cmd>"` — a command it may run when disk is low (pre-selects it in the launch dialog).
  It runs through the normal permission layer; tell the user up front that an unattended run needs
  it pre-allowed.
- `prune branches` — delete local branches of PRs confirmed `MERGED`.
- `file follow-ups` — open the follow-ups (Phase 1 step 6) as new issues.
- `per-issue agents` / `in-session` — force the mode (Phase 0 step 3); no probe runs.
- A push instruction is passed through to every `ship-auto` call unchanged. If the invocation
  carries none, remind the user once, up front and without pausing, that the final push may be gated
  by the permission layer and that re-invoking with an explicit push instruction makes the run fully
  autonomous.

## Process

### Phase 0: Preflight

1. Resolve `<base>` exactly as `dev-skills:ship-issue` Phase 0 step 3 does.
2. Require a clean tree (`git status --short`); if dirty, stop — a batch never stashes the user's
   own WIP.
3. **Mode.** `per-issue agents` / `in-session` in the arguments force the mode, and no probe runs;
   `per-issue agents` is honored only when `Task` is available in this session (else in-session). If
   a forced per-issue agent then cannot run `ship-auto`, the issue is recorded
   `not shipped: agent failed` per Phase 1 step 5. Otherwise **probe**: start one `Task` agent
   (`general-purpose`, no `model` override) with the prompt: "Do not do any work. Reply with exactly
   two lines: `agents: yes` if your own toolset includes a tool that starts subagents (`Task` or
   `agent`), else `agents: no`; and `skill: yes` if it includes the `Skill` tool, else
   `skill: no`." The mode is **per-issue agents** only when both read `yes`; any other reply, a
   failed probe, or `Task` unavailable in this session means **in-session**. The mode is not saved
   to `ship-batch.json` and adds no dialog question.
4. Resolve the queue (issue list or label query; an empty queue stops, before the dialog is
   asked). Skip and report each issue that has an open linked PR (`closedByPullRequestsReferences`,
   from the label query or `gh issue view <n> --json closedByPullRequestsReferences`). For each
   `merge-pr N`, `gh pr view N --json state,headRefName,url`; a non-`OPEN` one is recorded and
   dropped.
5. **Batch settings.** The dialog names the resolved queue, so it runs after step 4. First resolve
   the settings path via Bash (neither Read nor Write expands `$(...)`):
   `$(git rev-parse --path-format=absolute --git-common-dir)/dev-skills/ship-batch.json`, a per-repo,
   untracked file. Read the saved settings from that resolved absolute path (keys `merge`:
   `none`|`each`, `cleanup`: command string or null); a missing or unparseable file means no saved
   defaults. Ask one `AskUserQuestion` with two questions; each option names the action, its
   condition, and its concrete targets, and none is labeled as a "saved default":
   - *Merges*:
     - Label `Squash-merge this batch's PRs`; description states the full scope, e.g. `Run "gh pr
       merge <N> --squash" on the PRs this batch opens for #945, #946 and #966 (plus existing PR
       #N) once each one's CI is green and it reads OPEN and CLEAN; no other PR`. The issue list is
       the resolved queue; the `plus existing PR …` clause lists the surviving `merge-pr N`
       entries and is omitted when there are none.
     - `No merging`: nothing is merged, `merge-pr N` PRs included — each is recorded
       `open: no merging chosen`.
   - *Cleanup command*: the remembered or passed command when one exists, labeled with the command
     and described as `Run "<cmd>" when the disk check reads ≥ 90% used or < 10 GiB free, at most
     once per check`; "No cleanup command"; and, when no command is saved or passed, "Enter a
     command" — its description tells the user to type the command as their own free-text answer
     and states the same condition — so there are always at least 2 options. Choosing "Enter a
     command" without typing a command means "No cleanup command" (saved as `cleanup: null`);
     never ask a second time.

   The remembered choice is listed first and pre-selected; its label gets `(same as last run)`.
   Command-line `merge` / `merge-pr N` / `cleanup "<cmd>"` pre-select the matching option instead
   of the saved value, but the dialog still runs. After the answers, write the chosen values back to
   the resolved path with Write; a write under `.git/` may cost a permission approval at launch.
   The answers replace the flags for the rest of the run.
6. Run the disk check (below).
7. Print the mode and why (`probe`/`argument`), the queue, the flags, the cleanup pre-allow note
   if a cleanup command was chosen in the dialog, and the push reminder if no push instruction
   was given. Mint `<body path>` with !`mktemp -u -t ship-batch-body.XXXXXX` and `<title path>`
   with !`mktemp -u -t ship-batch-title.XXXXXX` (both used only by `file follow-ups`).

**Disk check** (Phase 0 and before every issue): `df -Pk .`, read the use% and available KB. Low
means use ≥ 90% or available < 10 GiB. When low: if a cleanup command was chosen and has not yet run
for this check, print one line immediately before running it —
`Disk <use>% used, <avail> free (low): running the chosen cleanup "<cmd>" per launch answer` — run
it once and re-check; if still low (or no cleanup command), stop the batch with outcome **low disk**,
reporting the numbers. Record any cleanup run in the report. If the permission layer denies the
cleanup command, record `cleanup denied by permission layer: <reason>` (never as a cleanup run), do
not retry, and make the low-disk stop reason say so, with the remedy: pre-allow the command or free
space by hand.

### Phase 1: Per issue, in order

1. **Clean tree.** If the tree is dirty (a previous run left changes),
   `git stash push -u -m "ship-batch: left after #<prev>"` and record the stash name. This runs
   before every `gh pr checkout`, every `dev-skills:babysit-pr` call (which requires a clean tree),
   every sync, and the Phase 2 `prune branches` checkout of `<base>`.
2. **Merge-queue drain** (only when the Merge option was picked): see below.
3. **Disk check.**
4. **Sync.** `git checkout <base>`, `git fetch origin <base>`, `git merge --ff-only origin/<base>`.
   If the fast-forward fails (local `<base>` diverged), stop the batch — never reset the user's
   `<base>`.
5. **Ship**, by mode.
   - **in-session**: invoke `dev-skills:ship-auto` via the `Skill` tool with `<issue>` plus any push
     instruction.
   - **per-issue agents**: start one `Task` agent (`general-purpose`, no `model` override, so the
     chain runs on the session model) per issue, one at a time — wait for it before step 6. Prompt:
     invoke `dev-skills:ship-auto` via the `Skill` tool with `<issue>` plus any push instruction;
     the orchestrator has already synced `<base>` and owns merging. While waiting on its own
     subagents the agent's interim turns send only `WAITING: <stage>`; its final reply begins with
     the exact first line `SHIP SUMMARY` followed by `ship-auto`'s final summary verbatim. Steps
     1-4 and the merge queue stay in the orchestrator, because they assume the single shared
     working tree. Act only on the message beginning `SHIP SUMMARY` (same tolerance as the loops'
     FINAL REPORT), and start no next-issue step until that message or the agent's completion
     arrives. If the agent completes without it, record the issue as `not shipped: agent failed`
     with what it returned and continue; never re-spawn, since a re-run would re-ship onto a
     partly-used branch.

   Issues run strictly one at a time in both modes.
6. **Record**, from `ship-auto`'s final summary: issue, PR URL (or the phase it stopped at and why),
   `babysit-pr`'s CI outcome, the **Decisions taken** list, any in-line-verification note
   (`Verification ran in-line: no subagents available.`) in `ship-auto`'s summary, and the
   follow-ups: the entries in `ship-auto`'s **Decisions taken** list that report a finding left
   unfixed or an escalated item. Excluded: `AFK:` lines, `Implementation:` lines, preflight
   defaults, `pr` defaults, and findings a finalize pass closed. A stopped issue is recorded and the
   batch moves on. When the Merge option was picked, an opened PR joins the merge queue.
7. **Continue.** After recording each issue (and after each merge-queue drain), go straight on to
   the next issue or Phase 2 **in the same turn** — a `ship-auto` final summary is a record to keep,
   never a reason to stop or wait. In per-issue agent mode, waiting for the agent's `SHIP SUMMARY` is
   not a stop: end the turn while the agent runs (only a short `WAITING: #<issue>` line), and on
   `SHIP SUMMARY` carry on with step 6 and the next issue in that same turn.

**Merge queue.** Drained before each issue's sync and once after the last issue. For each queued PR,
in order:

1. Clean-tree stash (step 1 above, recorded like the others), then `gh pr checkout <N>`; invoke
   `dev-skills:babysit-pr` via the `Skill` tool with the PR URL — it rebases onto the moved base
   (its resolver handles conflicts) and waits for CI.
2. If babysit's outcome is **green**, read `gh pr view <N> --json state,mergeStateStatus`; while
   `mergeStateStatus` is `UNKNOWN`, re-read it up to 5 times, pausing with a separate `sleep 10`
   call between `gh pr view` reads. If it then reads `BEHIND`/`DIRTY`, run `babysit-pr` once more
   and re-check. Merge only when `state` is `OPEN` and `mergeStateStatus` is `CLEAN`:
   `gh pr merge <N> --squash`, printing one line immediately before it:
   `Merging #<N> (opened by this batch for #<issue>): launch answer "<chosen merge option's description>"; CI green, mergeStateStatus CLEAN`
   — or, for a `merge-pr N` PR (existing, not opened by this batch):
   `Merging existing PR #<N> (merge-pr argument): launch answer "<chosen merge option's description>"; CI green, mergeStateStatus CLEAN`.
   Otherwise leave the PR open and record why (babysit outcome or merge state). If the permission
   layer denies `gh pr merge`, leave the PR open, record merge state
   `open: merge denied by permission layer: <denial reason>` (not as a babysit outcome), and do not
   retry. A PR that did not merge is not retried in a later drain.
3. Record the merge state. Never `--admin`, never `--auto`, never `--delete-branch` (pruning is the
   opt-in below).

### Phase 2: Wrap-up

- `prune branches`: for each PR this batch shipped or merged, after checking out `<base>`, if
  `gh pr view <N> --json state,headRefName,headRefOid` is `MERGED` and `git rev-parse <headRefName>`
  equals `headRefOid`, run `git branch -D <headRefName>` (squash merges defeat `-d`). Any other
  state, or a differing local tip, keeps the branch and lists it as a leftover.
- `file follow-ups`: for each recorded follow-up, write the item's summary line to `<title path>`
  and a body (follow-up text plus "Raised while shipping #<issue> in <PR URL>") to `<body path>`
  with Write, and run
  `gh api repos/{owner}/{repo}/issues -F title=@<title path> -F body=@<body path>` (the title never
  goes on the command line: summaries can contain backticks/`$`). Without the flag, follow-ups are
  only listed.

### Phase 3: Report

First line: the mode used. Then one table: issue | PR | CI | merge state (`merged`,
`open: <why>`, `—` when merging was not requested, `not shipped: <phase/why>`). In-line-verification
notes, by PR, go **above** the table in per-issue agent mode (the fan-out degraded after all) and
below it in in-session mode. Below the table: each run's **Decisions taken**, grouped by PR; then
leftovers — PRs still open (a PR whose merge was denied by the permission layer is listed with the
remedy: merge it by hand, or name the PR to merge in a message to the agent so the permission layer credits it), local branches left behind (`git branch` entries for this batch's PRs
not pruned), stashes the batch made, follow-ups (with issue URLs if filed), cleanup runs, and the
stop reason if the batch ended early. The report is also emitted when the batch stops early.

## Notes

- This skill holds no per-issue logic; the only agents it starts are the mode probe and, in per-issue
  agent mode, one agent per issue.
- It is the only skill in this plugin that merges a PR, and only when the Merge option is picked.
