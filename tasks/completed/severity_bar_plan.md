# Severity Bar in the Review Output Contract Plan

**GitHub Issue**: https://github.com/madesroches/dev-skills/issues/28

## Overview

The concrete-failure bar that decides **substantive** vs **trivial** exists only in autonomous
mode's severity challenger. Reviewers classify against a loose definition, so capped mode
(`/branch-review`, `/branch-review-loop`, `/implement-and-review`, non-AFK `/ship-issue`) has no
sharp bar, and several Phase 2 categories fit neither definition, so the same finding can change
severity from round to round. This plan moves the bar into the Phase 4 output contract of
`branch-review` and `design-review`, where severity is defined once. It adds a default landing for
each Phase 2 category and has both challengers cite the bar by reference instead of restating it.

## Current State

- `skills/branch-review/SKILL.md:109-127` (Phase 4): substantive is "a real bug,
  logic/race/security/type error, breakage, or missing handling that should be fixed", trivial is
  "style, naming, formatting, optional polish, or nitpick", and `why` is "what you verified that
  makes it a real problem".
- `skills/design-review/SKILL.md:146-182` (Phase 4): substantive is "a real design flaw,
  ambiguity, or correctness/ordering/breakage problem that should be fixed, **or** verified excess
  whose fix is deleting a work item or a section-scale block of prose". Resolved open questions are
  substantive (line 161). Trivial is "wording, formatting, optional polish, or nitpick".
- `skills/branch-review-loop/SKILL.md:311-323`: the challenger prompt already tells the agent to
  "Read the severity definitions in Phase 4", then restates its own bar ("the input or state, and
  the wrong outcome ..."; downgrade when hypothetical, unreachable input, or no changed outcome).
- `skills/design-review-loop/SKILL.md:400-413`: the mirror prompt. Its bar is "what an implementer
  following the plan as written would build wrong, get stuck on, or break", and it always keeps
  resolved open questions and deletion-scale excess.
- The loops' Notes (`branch-review-loop` line 400, `design-review-loop` line 503) and `CLAUDE.md`
  (the near-mirror bullet) describe the divergence as each challenger "phrasing the severity
  challenge's bar" for code or for a plan.

## Design

### `branch-review` Phase 4

Replace the two severity bullets with:

- **substantive**: the issue's `why` names the concrete failure it causes, meaning the input or
  state and the wrong outcome it leads to (a crash, wrong result, data loss, security hole, broken
  build, or an unhandled case real use reaches).
- **trivial**: everything else. That includes an issue whose failure is hypothetical, needs input
  the code cannot receive, or changes no outcome, and style, naming, formatting, consistency, or
  hardening without a named failure.

Then add a short **default landing** paragraph for the Phase 2 categories. The defaults apply when
no concrete failure can be named, and any category becomes substantive when its `why` names one:

- Bugs, logic and race errors, missing error handling, type safety holes, stale dependency
  declarations, security concerns: substantive when the failure is named, which a verified
  instance normally allows. A purely defensive variant is trivial.
- Performance: substantive when it names the input scale and the outcome (unbounded growth, a
  timeout); otherwise trivial.
- Duplicated patterns, API design issues, project convention violations, suppressed lints:
  trivial.
- Documentation: a doc that now describes behavior the diff removed or changed is substantive,
  because a reader following it fails. Missing docs for new surface and doc wording are trivial.
- Tests: existing tests the diff breaks (a broken build), new behavior in the silent-failure class
  (data corruption, auth/permissions, money, migrations, concurrency) left without an automated
  test, and a `## Manual Verification` entry the diff has moved past are substantive. Other
  coverage gaps, a manual entry a unit test should own, and test-cost findings are trivial.

Amend the `why` field: "what you verified that makes it a real problem; for a substantive issue,
the concrete failure". Field names stay as they are.

### `design-review` Phase 4

Same shape, with the plan version of the bar:

- **substantive**: the `why` names what an implementer following the plan as written would build
  wrong, get stuck on, or break. Two kinds are substantive by definition, with no failure to name:
  verified excess whose fix deletes a work item or a section-scale block of prose, and a resolved
  open question (the existing paragraph at line 161 stays).
- **trivial**: everything else, including wording, formatting, and cross-section consistency or
  completeness that changes nothing an implementer would do.

Default landing per category; any category is substantive when its `why` names an implementer
failure:

- Incorrect assumptions, missing steps, ordering errors, breaking changes, under-specification,
  type safety gaps, missing error handling: substantive when the failure is named.
- Contradictions: substantive when the two readings lead to different builds; otherwise trivial.
- Over-engineering and other excess: substantive when the fix deletes a work item or a
  section-scale block (the 1.20.0 rule); smaller excess is trivial.
- New dependencies: one that doesn't earn its place lands as excess (substantive when dropping it
  deletes a work item); version nits are trivial.
- Pattern violations and performance without a named scale: trivial.
- Test categories: test cost not earned, a manual check a unit test should cover, a manual check
  whose failure is silent, and a manual check the plan has moved past are substantive, because a
  confirmed instance names the failure: the implementer builds the wrong test tier or a
  verification step that cannot run. Other test strategy gaps are substantive only with a named failure.
- Documentation: an existing doc the plan would make inaccurate is substantive. A missing doc page
  for new surface is trivial.

`needs user decision` and the `requires user judgment:` prefix are unchanged.

### Challenger prompts (both loops, edited together)

In each `## Autonomous mode` item 4, replace the restated bar with a reference. Shared text:

> ... Read the severity definitions in Phase 4 of the file at `<review skill path>`, then read
> {the code at each issue's location on the current branch (`git diff <base>...HEAD` shows what
> the branch changed) | the plan and the code each issue's `why` cites}. Start from the position
> that each issue is trivial. An issue stays substantive only if it meets that Phase 4's
> substantive bar: you can state the concrete failure yourself, not just repeat the reviewer's
> `why`. You may downgrade, never upgrade or drop. Do not edit anything and do not spawn agents.

`design-review-loop` keeps its "Always keep two kinds" sentence, since it protects the 1.20.0
convention and already cites Phase 4 as the source. The `CHALLENGE REPORT` format, the timing, and
the downgrade handling do not change.

### Notes and project docs

- `branch-review-loop` Notes: replace "phrasing the severity challenge's bar for a plan (an
  implementer's failure, with resolved open questions and deletion-scale excess always kept)" with
  "taking the challenge's bar from `design-review`'s Phase 4 (an implementer's failure) and always
  keeping resolved open questions and deletion-scale excess". `design-review-loop` Notes: replace
  "phrasing the severity challenge's bar for code (a runtime failure)" with "taking the
  challenge's bar from `branch-review`'s Phase 4 (a runtime failure)". `design-review-loop` keeps
  its "Never let the challenge downgrade ..." sentence.
- `CLAUDE.md`: in the structured-issue-format bullet, say that the substantive bar (a `why` naming
  the concrete failure) and the per-category default landing live in Phase 4 too. In the
  near-mirror bullet, change "argues each substantive finding down to trivial unless it can name
  the concrete failure" to "... unless the finding meets Phase 4's substantive bar".

## Implementation Steps

1. `skills/branch-review/SKILL.md`: rewrite the Phase 4 severity bullets, add the default-landing
   paragraph, and amend the `why` field line.
2. `skills/design-review/SKILL.md`: the same for Phase 4. Keep the resolved-open-question
   paragraph, `needs user decision`, and the `requires user judgment:` paragraph intact.
3. `skills/branch-review-loop/SKILL.md` and `skills/design-review-loop/SKILL.md`: replace the
   restated bar in the challenger prompt (item 4) as in Design, and update the Notes' autonomous
   mode bullet. Edit both in one pass.
4. `CLAUDE.md`: update the two bullets as in Design.
5. `.claude-plugin/plugin.json`: version `1.37.0`. `CHANGELOG.md`: a `[1.37.0]` entry describing
   the bar moving into Phase 4, the category defaults, and the challengers citing it.
6. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify

- `skills/branch-review/SKILL.md`
- `skills/design-review/SKILL.md`
- `skills/branch-review-loop/SKILL.md`
- `skills/design-review-loop/SKILL.md`
- `CLAUDE.md`
- `CHANGELOG.md`
- `.claude-plugin/plugin.json`

## Trade-offs

- **Bar in Phase 4 vs. a challenger in capped mode too.** Running the challenger every round in
  capped mode would cost an agent per round. Putting the bar in the contract the reviewer already
  classifies against costs nothing, and the challenger stays an independent second read in
  autonomous mode only.
- **Unit-test coverage gaps are trivial in `branch-review`, while unit-testable manual entries are
  substantive in `design-review`.** In a plan, the test tier is what the implementer builds, so a
  wrong tier is a concrete build mistake. In a diff, a missing unit test causes no failure of the
  code. It is still fixed (by `/branch-review`'s apply step, the loops' finalize pass, or in-round
  in autonomous mode), but it no longer buys a review round. Silent-failure behavior stays
  substantive, so the 1.21.0 tier rule does not collapse.

## Documentation

`CLAUDE.md` and `CHANGELOG.md` (steps 4-5). `README.md` describes severity only generically, so it
needs no change.

## Testing Strategy

The change is prose in skill prompts. `scripts/validate.py` (frontmatter, version/CHANGELOG sync,
coverage, tool and model-tier checks) and `scripts/test_validate.py` must pass. Also check with
`grep -n "Downgrade it when that failure is hypothetical" skills/*-loop/SKILL.md` that the
restated bar is gone from both challengers (no output expected).
