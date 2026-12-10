# Review Loop Open Questions Plan

## Overview
`design-review-loop` records the `needs user decision` questions a reviewer sets aside only once, in
its Phase 5 finalize pass, after the loop has stopped. By then no reviewer will ever read them, so a
question the code could answer stays open, and the user re-runs the loop by hand to get it answered.
Record each round's new questions in the plan's `## Open Questions` as they arise, and let one more
round run so the next reviewer can resolve the answerable ones (removing them) or leave the rest.

## Current State
- `skills/design-review/SKILL.md:42` treats every `## Open Questions` entry as a candidate to
  resolve; if the code answers it, Phase 4 (`:161`) reports a substantive issue whose fix folds the
  answer into the plan and removes the entry. A question the code cannot settle is reported as
  `needs user decision` (`:166`). That machinery already works across rounds; the loop never feeds it.
- `skills/design-review-loop/SKILL.md` Phase 2 (`:147-155`) sets `needs user decision` questions and
  `requires user judgment:` fixes aside, never fixes them, and stops as "Nothing fixable remains"
  when only they are left (`:164`). Phase 3 runs only when substantive issues exist (`:188`). Phase 5
  (`:244-291`) is the only place they reach the plan, and only the last completed round's.
- Autonomous mode (`:322-411`) shares these phases; item 2 repeats the stop conditions, item 7 the
  Phase 5 record-only list, item 6 the in-round trivial fixing.
- `branch-review-loop` has no open-questions concept, so nothing there changes.

## Design
All edits are in `skills/design-review-loop/SKILL.md`.

**Bookkeeping (Phase 0).** Add a `recorded` list: summary + section of each `needs user decision`
question already written into the plan, matched against a round's questions the way `history` is
(summary/section).

**Record each round (Phase 2/3).** After the set-aside, a question is *new* if it matches nothing in
`recorded`. When a round has substantive issues, the Phase 3 fixer also receives the round's new
`needs user decision` questions as a record-only list and writes them into `## Open Questions`; it
then adds them to `recorded`. The record-only instructions currently in Phase 5 move to one shared
block that both phases reference (say-once), extended with two clauses:
- drop or rewrite an existing `## Open Questions` entry that this round's edits made moot (the
  staleness guard Phase 5 already has, now per round);
- a resolved-open-question fix removes its entry (already the reviewer's fix text) — no change.

`requires user judgment:` fixes are not recorded per round: they are choices about applying a fix,
not questions the code can answer, so they stay with Phase 5.

**Another round for new questions (Phase 2).** Amend *Nothing fixable remains*: when there are zero
substantive issues but the round has new questions, do not stop. Run the Phase 3 fixer with the
record-only list alone, commit as in Phase 4, and return to Phase 1. If the fixer made no edits (the
questions were already in the plan and `recorded` was a fuzzy-match miss), stop instead: the plan is
unchanged and another review would repeat this one. The next reviewer sees the entries and either
reports a resolved-question fix (a substantive round) or re-reports them, now matching `recorded`,
which ends the loop as *Nothing fixable*. No dedicated guard is needed: every question is either
resolved and removed or recorded once, so only a genuinely new question extends the loop. The round
cap, growth, and accretion stops apply unchanged; a question-only commit counts as a round and
contributes its line delta.

**Phase 5.** The record-only list becomes: the last completed round's `requires user judgment` items,
plus its `needs user decision` questions not in `recorded`. When the loop ended right after a
question round that list is empty, so Phase 5 is skipped if nothing else is left. The reviewer-failure
routing in Phase 1 and the Phase 6 wording (`:148`, `:317`) change from "recorded by Phase 5" to
"recorded as they arose, the remainder by Phase 5".

**Autonomous mode.** Same mechanics, stated by reference rather than copied: item 2's *nothing
fixable* stop gets the same exception; item 6 applies as written to a question round (its fixer also
receives the round's surviving trivials, since a fixer is running anyway); item 7's record-only list
is Phase 5's. No severity challenge runs on a question round (it has no substantive issues). No new
stop condition is needed.

**Notes and docs.** The Notes bullet on mirroring records that this mechanic is deliberately not in
`branch-review-loop`. `CLAUDE.md`'s finalize-pass bullet is updated: set-aside questions are recorded
per round, Phase 5 records only what is left.

## Implementation Steps
1. Edit `skills/design-review-loop/SKILL.md`: Phase 0 (`recorded`), Phase 1
   reviewer-failure routing, Phase 2 (set-aside sentence, *Nothing fixable* stop, question-round
   branch), Phase 3 (record-only input, shared instruction block, moot-entry clause), Phase 4
   (no-edit question round stops), Phase 5 (record-only list, reference the shared block, skip
   rule), Phase 6 wording, Autonomous items 2/6/7, and the mirroring Note.
2. Update `CLAUDE.md` finalize-pass bullet and the loop-mirroring bullet (new deliberate divergence).
3. Bump to 1.36.0 in `.claude-plugin/plugin.json` and add a `CHANGELOG.md` entry dated 2026-12-09.
4. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify
- `skills/design-review-loop/SKILL.md`
- `CLAUDE.md`
- `.claude-plugin/plugin.json`
- `CHANGELOG.md`

## Trade-offs
- **Carry questions forward in the orchestrator instead of writing them to the plan:** keeps the plan
  free of mid-loop text, but the reviewer is stateless, so it could not resolve what it cannot see.
  Writing them is the only channel the reviewer already reads.
- **Keep Phase 5 as the only recorder:** the status quo; answerable questions go unanswered.
- **Extend `branch-review-loop` too:** it has no `## Open Questions` equivalent, so there is nothing
  to record or resolve.
- **Cap question-only rounds at one:** rejected as redundant. Recorded questions don't count as new,
  and a fuzzy-match miss produces a no-edit fixer run, which stops the loop. The residual risk, a
  reviewer inventing a fresh question every round, is the same as inventing new substantive issues.

## Testing Strategy
The repo has no executable behavior beyond `scripts/validate.py`; this change is prompt text.
`validate.py` and `test_validate.py` cover frontmatter, version/CHANGELOG sync, allowed-tools and the
model-tier declaration, which this edit must leave passing. No new unit-testable logic is added.

## Manual Verification
Not automated because it needs live agents and a reviewer's judgment, and breakage is immediately
visible in the loop's output.
1. Take a plan with an inline `TBD` the codebase can answer, one the codebase cannot, and one
   substantive flaw. Run `/dev-skills:design-review-loop <plan>`. Expected: round 1 fixes the flaw and
   records both questions in `## Open Questions`; round 2 resolves and removes the answerable one;
   the unanswerable one stays and the loop stops as *Nothing fixable*, with no Phase 5 commit.
2. Run it on a plan whose only issue is an unanswerable question. Expected: one question-only commit,
   one more review round that re-reports it as already recorded, then stop.
