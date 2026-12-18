# Ship Batch Guardian Wording Plan

**GitHub Issue**: https://github.com/madesroches/dev-skills/issues/36

## Overview
Under a permission guardian (Fontaine `auto` mode), `ship-batch`'s launch-dialog answers did not
authorize the gated calls they were meant to: `gh pr merge <N> --squash` was denied because the
merge option ("merge each shipped PR once CI passes", labelled "saved default") named no target and
read as a standing grant, and the chosen cleanup `rm -rf …` was refused too. Reword the dialog so
each option names the action, its condition, and its concrete targets; drop the "saved default"
label; and have the orchestrator print the authorizing answer next to the fact that meets its
condition right before each gated call. A merge the permission layer still denies is reported as
such, with the user's remedy.

## Current State
All in `skills/ship-batch/SKILL.md`:
- Phase 0 step 2 (**Batch settings**) asks the dialog before the queue exists: *Merges* — "no
  merging; or merge each shipped PR once CI passes — the remembered choice listed first and labeled
  as the saved default"; *Cleanup command* — the remembered/passed command "(labeled saved
  default)", "No cleanup command", or "Enter a command".
- Phase 0 step 5 runs the disk check, which may run the cleanup command chosen in step 2.
- Phase 0 step 6 resolves the queue (issue list or label query, skips issues with an open linked
  PR, drops non-`OPEN` `merge-pr N`).
- **Disk check** paragraph: when low, runs the chosen cleanup once and re-checks.
- **Merge queue** step 2: merges with `gh pr merge <N> --squash` when `OPEN` and `CLEAN`, else
  records why; step 3 records the merge state.
- Phase 3 report: merge state column `merged`, `open: <why>`, `—`, `not shipped: …`.

## Design

### Phase 0 reorder
The dialog needs the resolved queue to name targets, and the disk check needs the dialog's cleanup
answer. New order: 1 base; 2 clean tree (was 3); 3 mode (was 4); 4 queue resolution (was 6);
5 batch settings dialog (was 2); 6 disk check (was 5); 7 printout (unchanged). Queue resolution
uses only arguments and `gh`, so moving it earlier changes nothing it depends on. An empty queue
still stops, now before the dialog is asked.

### Dialog wording (new step 5)
- *Merges* options:
  - Merge: label `Squash-merge this batch's PRs`; description states the full scope, e.g.
    `Run "gh pr merge <N> --squash" on the PRs this batch opens for #945, #946 and #966 (plus
    existing PR #N) once each one's CI is green and it reads OPEN and CLEAN; no other PR`. The
    issue list is the resolved queue; the `plus existing PR …` clause lists the surviving
    `merge-pr N` entries and is omitted when there are none.
  - `No merging`: nothing is merged, `merge-pr N` PRs included — each is recorded
    `open: no merging chosen`. `merge-pr N`, like `merge`, pre-selects the Merge option.
- *Cleanup command* options: the remembered or passed command, labelled with the command and
  described as `Run "<cmd>" when the disk check reads ≥ 90% used or < 10 GiB free, at most once per
  check`; `No cleanup command`; and the existing `Enter a command` option (its description also
  states that condition).
- The remembered choice is listed first and pre-selected; its label gets `(same as last run)`
  instead of `(saved default)`. Command-line `merge` / `cleanup "<cmd>"` still pre-select instead
  of the saved value. `ship-batch.json` keys and values are unchanged.

### Re-state the authorization before each gated call
- Merge queue step 2, immediately before `gh pr merge <N> --squash`, print one line:
  `Merging #<N> (opened by this batch for #<issue>): launch answer "<chosen merge option's description>"; CI green, mergeStateStatus CLEAN`.
  For a `merge-pr N` PR (existing, not opened by this batch):
  `Merging existing PR #<N> (merge-pr argument): launch answer "<chosen merge option's description>"; CI green, mergeStateStatus CLEAN`.
- Disk check, immediately before running the cleanup command, print one line:
  `Disk <use>% used, <avail> free (low): running the chosen cleanup "<cmd>" per launch answer`.

### Denied merge / denied cleanup
If `gh pr merge` is denied by the permission layer, leave the PR open, record merge state
`open: merge denied by permission layer: <denial reason>` (not as a babysit outcome), do not retry,
and list it in the Phase 3 leftovers with the remedy: merge it by hand, or name the PR to merge
in a message to the agent so the permission layer credits it.

If the cleanup command is denied, record `cleanup denied by permission layer: <reason>` (never as a
cleanup run), do not retry, and make the low-disk stop reason say so, with the remedy: pre-allow the
command or free space by hand.

## Implementation Steps
1. `skills/ship-batch/SKILL.md`:
   - Phase 0: reorder steps per Design and fix cross-references (`Phase 0 step 4` in the intro and
     Arguments → new step number for mode; "the batch-settings dialog in Phase 0" stays valid).
   - Rewrite the batch-settings step's two question bullets per **Dialog wording**.
   - Tie `merge-pr N` to the Merge option: Arguments bullet (pre-selects Merge; merges only when
     Merge is picked, else recorded `open: no merging chosen`), Phase 1 step 2 (drain only when
     Merge was picked), and the Notes line ("only when the Merge option is picked").
   - Disk check paragraph: add the pre-cleanup line and the denied-cleanup handling (per Design).
   - Merge queue step 2: add the pre-merge line and the denied-merge handling.
   - Phase 3 leftovers: denied merges with the remedy.
2. `CHANGELOG.md` `## [1.41.0] - 2026-12-18` entry; `.claude-plugin/plugin.json` → `1.41.0`
   (description unchanged).
3. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify
- `skills/ship-batch/SKILL.md`
- `CHANGELOG.md`, `.claude-plugin/plugin.json`

## Trade-offs
- **Full scope in the description, short label.** `AskUserQuestion` labels are a few words; the
  picked option's description is shown with it, so the target list goes there rather than
  truncating it into the label.

## Decisions
- AFK: `merge-pr N` PRs merge only when the launch dialog's Merge option (whose description names them) is picked; under `No merging` they are recorded `open: no merging chosen` — a gated merge never runs without a picked answer naming that PR (open question, option (a)).

## Documentation
CHANGELOG only. README and CLAUDE.md describe `ship-batch` at a level the wording change doesn't
touch.

## Testing Strategy
`scripts/validate.py` / `scripts/test_validate.py` in CI (frontmatter, version ↔ CHANGELOG). No
validate logic changes; the skill body is prompt text with no callable logic.

## Manual Verification
Whether a guardian credits the reworded answers depends on a real harness and model; a denial is
printed in the report, so a failure is visible, not silent.
1. In Fontaine `auto` mode, `/dev-skills:ship-batch <n> — merge` in a scratch repo. Expected: the
   merge option's description lists `#<n>`; before the merge the `Merging #<N> (opened by this batch for #<n>): launch answer …`
   line prints; the merge goes through, or the report shows `open: merge denied by permission
   layer: <reason>` with the remedy.
