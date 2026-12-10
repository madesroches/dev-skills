# Review Loop Open Questions Plan

## Overview
`design-review-loop` records the `needs user decision` questions a reviewer sets aside only once, in
its Phase 5 finalize pass, after the loop has stopped. By then no reviewer will ever read them, so a
question one reviewer could not settle but a later reviewer (or a later plan version) could answer
stays open, and the user re-runs the loop by hand to get it answered.
Record each round's new questions in the plan's `## Open Questions` as they arise, and let one more
round run so the next reviewer can resolve the answerable ones (removing them) or leave the rest.

## Current State
- `skills/design-review/SKILL.md:42` treats every `## Open Questions` entry as a candidate to
  resolve; if the code answers it, Phase 4 (`:161`) reports a substantive issue whose fix folds the
  answer into the plan and removes the entry. A question the code cannot settle is reported as
  `needs user decision` (`:166`). That machinery already works across rounds; the loop never feeds it.
- `skills/design-review-loop/SKILL.md` Phase 2 (`:146-153`, the set-aside sentence at `:148`) sets `needs user decision` questions and
  `requires user judgment:` fixes aside, never fixes them, and stops as "Nothing fixable remains"
  when only they are left (`:167`). Phase 3 runs only when substantive issues exist (`:187`). Phase 5
  (`:239-295`) is the only place they reach the plan, and only the last completed round's.
- Autonomous mode (`:328-424`) shares these phases; item 2 repeats the stop conditions, item 7 the
  Phase 5 record-only list, item 6 the in-round trivial fixing.

## Design
All edits are in `skills/design-review-loop/SKILL.md`.

**Bookkeeping (Phase 0).** Add a `recorded` list: summary + section of each `needs user decision`
question already written into the plan, matched against a round's questions the way `history` is
(summary/section).

**Record each round (Phase 2/3).** After the set-aside, a question is *new* if it matches nothing in
`recorded`. When a round has substantive issues, the Phase 3 fixer also receives the round's new
`needs user decision` questions as a record-only list and writes them into `## Open Questions`; after the
fixer returns (in any round, including a question round and one that hits the no-edit stop below), the
orchestrator adds them to `recorded`. The record-only instructions currently in Phase 5 move to one shared
block that both phases reference (say-once), extended with one clause:
- drop or rewrite an existing `## Open Questions` entry that this round's edits made moot (the
  staleness guard Phase 5 already has, now per round).

`requires user judgment:` fixes are not recorded per round: they are choices about applying a fix,
not questions the code can answer, so they stay with Phase 5.

**Another round for new questions (Phase 2).** Amend *Nothing fixable remains*: when there are zero
substantive issues but the round has new questions, do not stop. Run the Phase 3 fixer with the
record-only list alone, commit as in Phase 4, and return to Phase 1. If the fixer made no `## Open Questions` (record-only) edits, whatever trivials it fixed (the
questions were already in the plan and `recorded` was a fuzzy-match miss), stop instead, reported as *nothing fixable* and
going to Phase 5 as that stop does: the plan is unchanged and another review would repeat this one.
A question round appends its trivials to `deferred` (default mode) and adds nothing to `history`. The next reviewer sees the entries and either
reports a resolved-question fix (a substantive round) or re-reports them, now matching `recorded`,
which ends the loop as *Nothing fixable*. The round
cap and growth stops apply unchanged; a question-only commit counts as a round and contributes its
line delta. Accretion leaves question-only rounds out of its comparison, comparing each round with
the last round that had substantive issues.

**Phase 5.** The record-only list becomes: the last completed round's `requires user judgment` items,
plus its `needs user decision` questions not in `recorded`. When the loop ended right after a
question round that list is empty, so Phase 5 is skipped when every set-aside question is already in `recorded` and nothing else is left. The reviewer-failure
routing in Phase 1 and the Phase 2/Phase 6 wording (`:148`, `:318`) change from "recorded by Phase 5"
to "recorded as they arose, the remainder by Phase 5". Phase 6 lists only the `needs user decision`
questions still open at the end (the last completed round's set-aside questions); an entry leaves
`recorded` when a round resolves it.

**Autonomous mode.** Same mechanics, stated by reference rather than copied: item 2's *nothing
fixable* stop gets the same exception; item 6 is extended to question rounds: their fixer also
gets the round's surviving trivials, since a fixer is running anyway, but the no-edit stop is
scoped the same way (no record-only edits, whatever trivials it fixed); item 7's record-only list
is Phase 5's. No severity challenge runs on a question round (it has no substantive issues). No new
stop condition is needed.

**Notes and docs.** The Notes bullet on mirroring records that this mechanic is deliberately not in
`branch-review-loop`, and the Autonomous-mode Note (loop and `branch-review-loop`) and `CLAUDE.md`'s
autonomous mirroring clause name the question-round carve-out in items 2 and 6 as a deliberate difference. `CLAUDE.md`'s finalize-pass bullet is updated: set-aside questions are recorded
per round, Phase 5 records only what is left.

## Implementation Steps
1. Edit `skills/design-review-loop/SKILL.md`: Phase 0 (`recorded`), Phase 1
   reviewer-failure routing, Phase 2 (set-aside sentence, *Nothing fixable* stop, question-round
   branch), Roles and the intro (a fixer also runs on a question-only round), Phase 3 (pre-fix print gets a
   question-round label such as `Round N — recording Y open question(s):`, record-only input, shared instruction block, moot-entry clause), Phase 4
   (no-edit question round stops), Phase 5 (record-only list, reference the shared block, skip
   rule), Phase 6 wording, Autonomous items 2/6/7, and the mirroring Note.
2. Update the Notes bullet in `skills/branch-review-loop/SKILL.md` that lists the mechanics
   `design-review-loop` deliberately has and it lacks (two become three, naming per-round
   open-question recording), and its Autonomous-mode Note, which lists the differences between the two autonomous sections.
3. Update `CLAUDE.md` finalize-pass bullet and the loop-mirroring bullet (new deliberate divergence), including its autonomous mirroring sentence.
4. Bump to 1.36.0 in `.claude-plugin/plugin.json` and add a `CHANGELOG.md` entry dated 2026-12-09.
5. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify
- `skills/design-review-loop/SKILL.md`
- `skills/branch-review-loop/SKILL.md`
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

## Decisions
- AFK: Manual Verification item 1 now expects round 2 to resolve the question in a fix commit and round 3 to stop as *Clean* (a resolved open question is a substantive finding per `design-review`), not *Nothing fixable*.

## Testing Strategy
The repo has no executable behavior beyond `scripts/validate.py`; this change is prompt text.
`validate.py` and `test_validate.py` cover frontmatter, version/CHANGELOG sync, allowed-tools and the
model-tier declaration, which this edit must leave passing. No new unit-testable logic is added.

## Manual Verification
Not automated because it needs live agents and a reviewer's judgment, and breakage is immediately
visible in the loop's output.
1. Take a plan with one substantive flaw and a question round 1's reviewer sets aside as `needs user
   decision`, whose answer only becomes available once round 1's fix lands. Run
   `/dev-skills:design-review-loop <plan>`. Expected: round 1 fixes the flaw and records the question
   in `## Open Questions`; round 2 resolves and removes it in a fix commit; round 3 then stops as
   *Clean*, with no Phase 5 commit.
2. Run it on a plan whose only issue is an unanswerable question. Expected: one question-only commit,
   one more review round that re-reports it as already recorded, then stop.
