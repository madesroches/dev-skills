# Changelog

All notable changes to the `dev-skills` plugin are documented in this file.

## [1.41.0] - 2026-12-18

`/ship-batch`: launch-dialog wording a permission guardian can credit.

- The dialog now runs after the queue is resolved and names the action, condition and concrete
  targets of each option (the PRs to squash-merge, the cleanup command and its disk condition);
  the "saved default" label is replaced by `(same as last run)`. `merge-pr N` pre-selects Merge and
  merges only when Merge is picked.
- The orchestrator prints the authorizing answer next to the fact that meets its condition right
  before each `gh pr merge` and each cleanup run.
- A merge or cleanup the permission layer denies is reported as such, with the user's remedy.

## [1.40.0] - 2026-12-15

`/ship-batch`: per-issue agent mode.

- `ship-batch` picks a mode at launch with a capability probe: one agent per issue (each runs
  `ship-auto` and returns its summary) where subagents can start subagents and invoke skills, else
  the in-session mode of 1.39.0. `per-issue agents` / `in-session` arguments override the probe.
- The report names the mode and lists in-line-verification notes first in per-issue agent mode.

## [1.39.0] - 2026-12-15

`/ship-batch`: ship a queue of issues one at a time.

- New `ship-batch` skill runs `ship-auto` per issue (labelled queue or explicit list), syncing the
  base branch between issues, guarding disk space, optionally merging each PR via `babysit-pr`
  (`merge`, `merge-pr N`), pruning merged branches, filing follow-ups, and printing one report.
- `ship-issue`'s AFK mode states the chain never merges, enables auto-merge, or approves a PR.
- Scratch paths use `mktemp -t` (honours `$TMPDIR`) instead of hardcoded `/tmp`; `validate.py`
  gains check 8 to reject hardcoded `/tmp/` in `mktemp` templates.
- `branch-review` and `design-review` say so when verification ran in-line without subagents; the
  review loops and `ship-issue` relay it.
- `babysit-pr`'s conflict resolver keeps both entries added under the same changelog heading.

## [1.38.0] - 2026-12-09

The implementer has a channel back to the plan.

- `implement`'s implementer records each deliberate departure from the plan as an `Implementation:`
  line in the plan's `## Decisions`, commits the plan file, and returns a `Decisions:` list that
  `implement` relays. Departures that change what is delivered remain `BLOCKED:`.
- `implement`'s `BLOCKED:` report appends `git status --short` and says edits were left in place.
- `branch-review` treats `## Decisions` entries as settled; `pr` counts a step they record as
  dropped or changed as complete; `ship-issue` surfaces the `Implementation:` lines in full.

## [1.37.0] - 2026-12-09

The severity bar lives in the review output contract.

- `branch-review` and `design-review` Phase 4 now define substantive as a `why` that names the
  concrete failure (an implementer failure for plans), with a default landing for each Phase 2
  category, so capped-mode reviews classify against the same bar autonomous mode used.
- Both loops' severity challengers cite that Phase 4 bar instead of restating it.

## [1.36.0] - 2026-12-09

Open questions are recorded per round.

- `design-review-loop` now writes each round's new `needs user decision` questions into the plan's
  `## Open Questions` as they arise, and runs one more review round when a round has only new
  questions, so a later reviewer can resolve the ones the code can answer. Phase 5 records only
  what is left. A question round that edits no `## Open Questions` entry stops as nothing fixable.
- This is deliberately not mirrored in `branch-review-loop`, whose Notes and `CLAUDE.md` record it.

## [1.35.1] - 2026-12-02

Open questions reach the plan.

- `design-review-loop`'s finalize pass now writes each `needs user decision` question and
  `requires user judgment` fix from the last completed round into the plan's `## Open Questions`
  (creating the section if needed, skipping questions already listed). Before, these appeared only
  in the final summary whenever the reviewer raised them from outside that section, for example from an
  inline `TBD`, so they never reached the plan. The pass now runs even when these are the only
  leftovers.
- `design-review`'s interactive Phase 5 adds any `needs user decision` question missing from
  `## Open Questions` when it applies fixes.

## [1.35.0] - 2026-11-25

Quieter CI watching in `babysit-pr`.

- `babysit-pr` watches CI with `Monitor` running a quiet poll loop that prints one line per state change
  (`FAILED: <name>`, `ALL DONE: ...`, `NO CHECKS`) instead of `gh pr checks --watch`, which reprinted the
  full table every 10 seconds. `--watch` remains the fallback when `Monitor` is unavailable.
- New rule: a still-running watch (unexpired Monitor, or a Bash command moved to the background) is not a
  failure and is never cancelled and restarted.
- `scripts/validate.py` treats `Monitor` as a heuristic tool that must be declared in `allowed-tools`.

## [1.34.0] - 2026-11-14

Ship an existing plan.

- `/ship-issue` and `/ship-auto` accept a path to an existing plan file (`tasks/*.md`) instead of an
  issue: they skip the issue fetch and `design` and start at plan hardening, or at implementation with
  the `start at implementation` hint. The branch is named from the plan filename, and `pr` links an
  issue only if the plan carries a `**GitHub Issue**:` line.

## [1.33.0] - 2026-11-14

Issue triage for the ship chain.

- New `/triage-issues`: scans open GitHub issues and applies a `bot-ready` label (overridable) to the ones a
  conservative bot (`/ship-issue`, `/ship-auto`) can complete without guessing. One `{{thinking}}` judge per
  issue rules out UX work, unmet dependencies, high-risk changes, and underspecified issues; the orchestrator
  verifies blocker state. Supports `limit`, `recheck`, and `dry run`.

## [1.32.0] - 2026-10-31

Skills name models by role, and implementation is split from review in the ship chain.

- Skills use `{{coding}}` and `{{thinking}}` instead of `sonnet`/`opus`. One canonical "Model tiers"
  declaration per skill binds them to aliases; remap the aliases with
  `ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_OPUS_MODEL` or edit the declaration. See
  README "Using other models".
- `scripts/validate.py` check 7 enforces the declaration, bans model names elsewhere, and rejects
  unknown `{{...}}` tokens. New `scripts/test_validate.py` unit-tests it and runs in CI.
- New `/implement` skill: the implementation half of `/implement-and-review`, ending with a
  `BLOCKED:`-or-success report. `/implement-and-review` is now a thin wrapper over `implement` and
  `branch-review-loop`.
- `/ship-issue` invokes `implement` and `branch-review-loop` directly instead of
  `implement-and-review`, and requests a `{{thinking}}` reviewer from its plan loop too.
  `/ship-auto` authors the plan on the session model, so start it on the strong model.

## [1.31.0] - 2026-10-30

`/pr` appends changelog entries at the end of their subject section.

- When a changelog splits its categories into subject sections (e.g. `#### Guardian` under
  `### Added`), `pr` picks the section from the issue's or PR's `area:` label and adds the entry at
  the end, so branches on different subjects rebase without a changelog conflict. A changelog
  convention the project documents (`CONTRIBUTING.md`, `CLAUDE.md`, `AGENTS.md`) now overrides the
  skill's defaults, and `## [Unreleased]` is recognized as well as `## Unreleased`.

## [1.30.1] - 2026-10-25

Skills now invoke one another by plugin-qualified name.

- `ship-issue`, `ship-auto`, `implement-and-review`, and the two autonomous wrappers call
  `dev-skills:<name>` instead of the bare name. A bare `design` resolved to Claude Code's built-in
  `/design` command, which refuses model invocation, and `/ship-auto` stopped at its first stage.
- `scripts/validate.py` fails on any bare invocation of this plugin's skills.

## [1.30.0] - 2026-10-25

`/pr` rebases branches that already have an upstream.

- A published branch that is behind the base is now rebased (conflicts resolved as in 1.29.0) and pushed
  with `--force-with-lease` against the recorded remote tip. If the remote has commits the local branch
  lacks, `pr` still stops and reports.

## [1.29.0] - 2026-10-25

`/pr` resolves rebase conflicts instead of stopping.

- When the pre-push rebase onto the base conflicts, a fresh sonnet resolver agent edits the conflicted
  files to keep both sides' intent, as in `babysit-pr`. Ambiguity, leftover markers, or more than 5 stops
  abort the rebase and report. Resolutions are listed in the output and the PR body.

## [1.28.0] - 2026-10-25

`/babysit-pr` resolves rebase conflicts instead of stopping.

- When rebasing onto the base hits conflicts, a fresh sonnet resolver agent edits the conflicted files to
  keep both sides' intent; the orchestrator stages and continues the rebase. Ambiguous conflicts, leftover
  markers, or more than 5 stops abort the rebase and report. Every resolution is listed in the summary.

## [1.27.0] - 2026-10-25

`/babysit-pr` keeps the PR branch current with its base.

- When the PR goes `BEHIND` or conflicting because other changes landed, `babysit-pr` rebases onto
  `origin/<base>` and pushes with `--force-with-lease` (the lease refuses if someone else pushed to the
  branch), then re-watches CI. Conflicts abort the rebase and are reported; rebases are capped at 3 per run.

## [1.26.0] - 2026-10-25

`/pr` rebases onto the latest base before its first push.

- `pr` Phase 5 fetches `origin/<base>` and rebases a never-pushed branch onto it before pushing, aborting
  and reporting on conflicts and re-running the checks if the rebase applied. A branch that already has an
  upstream is not rebased (it would need a force-push); the existing ahead/behind rules still apply.

## [1.25.0] - 2026-10-25

New `/babysit-pr` skill; `/ship-auto` now watches CI after opening the PR.

- Add `babysit-pr`: watches a PR's CI checks, and on failure dispatches a fresh `sonnet` fixer agent,
  commits and pushes its fix, and watches again. Bounded by a fix-attempt cap (default 3); non-code
  failures are re-run once rather than sent to a fixer.
- `ship-issue` AFK mode (so `/ship-auto`) invokes `babysit-pr` after `pr` pushes and opens the PR, and
  reports its outcome in the final summary. It never hard-stops the chain.

## [1.24.0] - 2026-10-24

Autonomous design review no longer limits plan size.

- `design-review-loop` autonomous mode (and so `/autonomous-design-review-loop`, `/ship-auto`) drops the
  growth stop condition; plan size is still tracked and reported in the final summary. Non-convergence and
  escalation remain the guards against a loop that cannot make progress. Interactive mode is unchanged.

## [1.23.0] - 2026-10-21

Autonomous loops now challenge the severity reviewers assign.

- `branch-review-loop` and `design-review-loop` autonomous mode (and so `/autonomous-branch-review-loop`,
  `/autonomous-design-review-loop`, `/ship-auto`): each round with substantive findings spawns a fresh
  challenger agent on the reviewer model that starts from "trivial" and keeps a finding substantive only if
  it can name the concrete failure. Downgraded findings become in-round trivials (ledgered, never extending
  the loop), the challenge runs before the ledger filter so escalation fires only on findings that survive
  it, a failed challenge keeps the reviewer's severities, and the final summary lists each downgrade with its
  reason. The plan challenger always keeps resolved open questions and deletion-scale excess

## [1.22.0] - 2026-10-21

Adds autonomous review loops and `/ship-auto`.

- New `/autonomous-branch-review-loop` and `/autonomous-design-review-loop`: thin wrappers that invoke the
  base loop in a new **autonomous mode** (an `## Autonomous mode` section in each loop): no round cap, the
  round-cap and oscillation-accretion stops dropped (non-convergence, and growth for plans, remain), a new
  *escalation* stop when a substantive finding re-raises an already-ledgered trivial, and
  trivial issues fixed in the round they appear, with a `trivial_ledger` that stops a later round from
  repeating, refining, or reversing an earlier trivial fix
- New `/ship-auto`: a thin wrapper that invokes `ship-issue` in **AFK mode**. It never prompts (dirty tree is
  stashed, branch mismatch takes a new branch), uses the autonomous plan loop, adds a decision pass that
  resolves open questions conservatively into `## Decisions` as `AFK:` lines, and leads its final summary
  with the decisions taken, which also appear in the PR body
- `implement-and-review` accepts `autonomous mode` and then runs `autonomous-branch-review-loop`
- `pr` accepts `AFK mode`: each prompt takes a default and the output lists `Decisions taken (AFK mode):`;
  the PR body gets a `## Decisions taken` section with those defaults and any list the caller passes
- `ship-issue` Phase 1 now stages the `tasks/<slug>_mockups/` folder with the plan commit, so it no longer
  trips the dirty-tree prompt downstream

## [1.21.2] - 2026-10-15

Fixes the 1.21.1 report-once fix, which could not be obeyed: agents only run in the background, so a
reviewer can receive verifier verdicts only by ending its turn, and whatever it wrote then reached the loop.

- `design-review-loop` and `branch-review-loop`: the orchestrator now acts only on a reviewer message whose
  first line is `FINAL REPORT` (emphasis, heading markup and a trailing colon tolerated), as soon as it
  arrives — waiting for the completion notification as well stalled the loop, since that notification may
  only be delivered on the user's next input. All other reviewer messages are ignored, and stray reports
  from earlier rounds are noted in the final summary instead of being mixed in
- `design-review-loop` and `branch-review-loop`: if a reviewer completes without a `FINAL REPORT`, a fresh
  reviewer is re-spawned once for the same round; a second failure stops the loop as **reviewer failure**,
  which still runs the finalize pass over the last completed round's trivial issues (taken from its
  `FINAL REPORT`) and makes the final summary say whether no review completed or the last fix round went
  unreviewed
- `design-review` and `branch-review` Phase 3, and the loop reviewer prompts: dropped "don't end your turn";
  while verifiers are pending the reviewer ends its turn with only `WAITING: <n> verifier(s) pending`

## [1.21.1] - 2026-10-15

Fixes the reviewer sending its report twice.

- `design-review` and `branch-review` Phase 3: verifier agents may run in the background, so the
  reviewer must not write its Phase 4 output or end its turn until every verifier has returned
- `design-review-loop` and `branch-review-loop` reviewer prompts: return the report exactly once,
  only after all verification has finished, never a partial or interim one. Previously the first
  (provisional) report could reach the loop before verification dropped false positives

## [1.21.0] - 2026-09-02

Adds a verification-tier convention so plans stop defaulting to live-DB integration tests for logic
a unit test covers, and so the code reviewer stops re-adding those tests after a plan declines them.

- `design`'s plan template gains a `## Manual Verification` section — ordered steps with the exact
  command and expected result — for checks worth running by hand but not worth maintaining as tests
- A **strict tier rule** in `design`'s guidelines governs what goes where: anything a unit test can
  cover gets a unit test (any behavior reachable by calling code with constructed inputs — tedium
  is never a reason to route it to a manual step); past that, a manual step when breakage is
  immediately visible, and an automated test when the failure would be **silent** (data corruption,
  auth/permissions, money, migrations, concurrency)
- A **bug seen in the wild** earns an automated regression test at whatever tier reproduces it —
  live DB or container included. Both reviewers' test-cost categories exempt such a test, so a
  regression test can no longer be deleted as "not earning its cost" or stepped down to a tier that
  no longer reproduces the bug
- `design-review` treats `## Manual Verification` entries as settled the way it treats
  `## Decisions` — settled on cost, not on tier. It no longer raises "no integration coverage"
  against behavior an entry covers, but gains categories for entries in the wrong tier — one a
  unit test should own, one whose failure would be silent — and for a stale entry whose command,
  flag, or subcommand appears in neither the code nor the plan's implementation steps
- `branch-review` now reads the branch's plan file (Phase 1) — from the branch diff, or by
  matching the branch name against `tasks/`/`tasks/completed/` when the plan was committed before
  the branch point — and scopes "new code without tests" around its `## Manual Verification`
  entries. This was the leak: the review loop would re-add the
  exact tests a plan had declined, round after round. Entries stay reviewable — flagged when the
  diff has moved past the command, when a unit test could reach the behavior, or when the failure
  would be silent
- `implement-and-review`'s implementer runs the plan's manual steps once (non-interactive ones
  only), reports their real output, and fixes mismatches before committing — explicitly without
  converting them into automated tests. Its summary names the steps it ran and the ones it
  skipped, with the reason, so a skipped check isn't dropped silently in the autonomous chain
- `/pr` copies `## Manual Verification` verbatim into the PR's `## Test plan`, so a reviewer can
  re-run the manual checks from the PR body

## [1.20.0] - 2026-08-31

Fixes an overdesign tendency in plan review: across observed runs every review-driven commit grew
the plan and only hand edits ever shrank it, because the reviewer's categories were all gap-shaped,
the fixer's only compliant move was insertion, and the loop's stop conditions specifically exempted
net-new findings.

- `design-review` now scans in **two directions**: once for gaps, once for excess (rationale argued
  twice, defenses of uncontested decisions, justification far longer than the instruction it
  supports, work items the goal doesn't require). A finding whose fix is a deletion is a finding,
  verified by confirming the passage removes no step, ordering constraint, or recorded decision
- Verified excess is **substantive**, not trivial, when the fix deletes a work item or a
  section-scale block of prose — so the loop fixes it in-round instead of deferring it
- A `## Decisions` section (one line per settled choice, accepted risk, or declined alternative) is
  now a recognized plan convention: `design` writes it into the plan template, `design-review`
  treats its entries as settled, and the loop's fixer records "user decided X / risk Y accepted" as
  one line there instead of a defensive paragraph aimed at the next stateless reviewer
- A confirmed issue whose only fix **introduces new design surface** (a new name, sentinel,
  mechanism, or convention) is reported with its fix prefixed `requires user judgment:`; the loop
  surfaces it for the user instead of autonomously applying a taste decision
- `design-review-loop` tracks the plan's baseline line count and each round's net delta, reports
  the trajectory every run, and stops on **growth** — monotonic growth past a 10% budget (a default
  the caller can override, like the round cap)
- The oscillation stop condition no longer exempts net-new findings: it fires when substantive
  counts fail to decline for **two consecutive rounds**, the signature of a loop manufacturing its
  own review surface. Mirrored in `branch-review-loop`
- Both loops reconcile re-reported trivials against their own deferral ledger, so a fresh
  reviewer's reclassification can't inflate the substantive count the stop conditions key on
- Both loops' fixers are told to delete when the fix is a deletion, and both now report plainly
  when the finalize pass was handed unresolved *substantive* issues rather than routine leftovers

## [1.19.0] - 2026-08-26

- `pr` now moves a plan's associated `tasks/<slug>_mockups/` folder to `tasks/completed/` alongside the plan file, instead of leaving it behind in `tasks/`

## [1.18.0] - 2026-08-17

- Both review skills now judge whether tests earn their cost, not just whether tests exist: a new candidate category flags live-DB/real-service/network/container-backed tests for logic a unit test would cover fully, integration tests that only assert pure-function behavior, tests duplicating existing coverage, tests asserting their own mocks, and heavyweight fixtures added for a change that doesn't touch the dependency they exercise
- Each has a matching verification step that requires proving the cheap test couldn't catch it *and* that a cheaper seam already exists in the repo — dismissing the candidate when the real dependency is itself under test (schema, migration, driver, wire format, transaction semantics) or when building a seam would cost more than the test saves
- `design-review`'s "no integration coverage" gap is scoped to where components genuinely interact, so it no longer reads as a blanket push for heavier tests

## [1.17.0] - 2026-08-07

- `design` adds a Phase 4 that builds self-contained HTML mockups for features with a strong UX/UI component, styled to match the app's existing fonts/colors/components; when multiple layouts are equally valid it builds 2-3 options instead of picking one, and the plan's new Mockups section links to them
- Mockups are local files only — the skill never uses the Artifact tool to publish them

## [1.16.0] - 2026-07-30

- Both loop skills now end with a finalize pass that fixes everything the loop left behind — the trivial issues it skips each round, plus any substantive issues still open when it stops on cap/non-convergence/oscillation — and commits it (`design-review-loop` still leaves `needs user decision` questions for the user)
- `implement-and-review` drops its own finalize phase; that cleanup is now the review loop's job, so the skill is again a pure composition with no deviation
- `ship-issue` reports each loop's finalize outcome instead of assuming leftovers get carried forward

## [1.15.0] - 2026-07-29

- Remove the loop skills' preflight warning about `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` — a depth of 2 increases token use too much for some use cases to recommend by default

## [1.14.0] - 2026-07-23

- Parameterize `design-review-loop`'s reviewer model the same way `branch-review-loop` already is, so callers can request a stronger model for plan review
- Move severity classification and the structured issue format (severity/summary/location/why/fix) into `branch-review` and `design-review` Phase 4; the loop skills now consume that contract instead of restating it
- `design-review` reports open questions needing a user decision as their own category instead of shoehorning them into `trivial`
- Add documentation-gap candidate to `branch-review`, matching `design-review`
- `ship-issue` verifies an existing feature branch actually references the issue before piling commits onto it, asking otherwise
- Make `design-review`'s dependency-version lookups best-effort so a blocked network command can't stall an autonomous loop
- `/pr` handles a diverged/behind branch explicitly at push time: stop and report, never force-push
- Add `scripts/validate.py` and a GitHub Actions workflow checking frontmatter, version↔changelog sync, manifest description sync, README coverage, and tool declarations
- Note in both loop skills that they are deliberate mirrors and shared-mechanics changes must be applied to both
- Update README installation instructions to the current plugin marketplace flow
- Backfill changelog entries for 1.10.0–1.13.0

## [1.13.0] - 2026-07-23

- Parameterize `branch-review-loop`'s reviewer model (optional override, same mechanism as the round cap)
- `implement-and-review` invokes `branch-review-loop` directly via the `Skill` tool (opus reviewer, round cap 10) instead of reading its file as text with deviations

## [1.12.0] - 2026-07-23

- Warn in loop-skill preflight when `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` < 2, since the reviewer's parallel verification needs nested subagent spawning

## [1.11.0] - 2026-07-09

- `branch-review` treats lint suppressions introduced by the diff (`#[allow(clippy::...)]` etc.) as candidates and verifies whether each hides a real concern

## [1.10.0] - 2026-07-06

- `design-review` scrutinizes new dependencies on two axes: value earned and whether the latest stable version is pinned
- Raise `design-review-loop` round cap to 10 in `ship-issue`
- `ship-issue` reminds the user up front to give an explicit push instruction when the invocation lacks one, so the final push (and CI) isn't gated by the permission layer

## [1.9.0] - 2026-07-04

- Stop `ship-issue` from halting after design: run the chain autonomously, pausing only on hard blockers
- Open questions are no longer a stop condition — `design-review` resolves them from the codebase
- `design-review` treats plan open questions as candidates to answer; loop folds answers in or flags user-decision ones

## [1.8.0] - 2026-07-04

- Add `ship-issue` skill: chain design → design-review-loop → implement-and-review → pr for a GitHub issue
- Ask about dirty tree before branching; handle detached HEAD in preflight
- Allow `AskUserQuestion` and ask before baseline-committing a dirty tree

## [1.7.0] - 2026-07-04

- Use merge-base diffs, detect base branch, forbid AI attribution everywhere
- Fix wording nits in `implement-and-review`; sync marketplace description
- Guard against running `implement-and-review` on the base branch
- State no-attribution rule as `implement-and-review`'s own
- Describe all `implement-and-review` deviations in CLAUDE.md
- Resolve review-skill path in preflight; clarify opus override precedence

## [1.6.0] - 2026-07-04

- Add `implement-and-review` skill

## [1.5.0] - 2026-07-03

- Tighten skill permissions and loop round-cap wording
- Use unique per-invocation commit-msg scratch files in loop skills
- Pin fixer agents to sonnet in review loop skills

## [1.4.0] - 2026-06-23

- Add documentation gap check to `design-review` skill
- Fix loop-skill commit-msg write path to use `/tmp`

## [1.3.0] - 2026-06-13

- Print fix summary before fixer agent in loop skills
- Add loop skills to README skill table

## [1.2.0] - 2026-05-26

- Make loop-skill round commits meaningful and checker-safe

## [1.1.0] - 2026-05-26

- Harden skill-path resolution against trailing slash

## [1.0.1] - 2026-05-26

- Add `design-review-loop` and `branch-review-loop` skills; simplify review Phase 5
- Fix loop skills passing relative path to reviewer subagent
- Add `.gitignore` for local Claude settings and editor files
- Add CLAUDE.md with plugin architecture and conventions
- Switch license from MIT to Apache 2.0
- Add `marketplace.json` for plugin registry

## [1.0.0] - 2026-03-21

- Initial release: `pr`, `design`, `design-review`, and `branch-review` skills
