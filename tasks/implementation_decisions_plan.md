# Implementation Decisions Channel Plan

**GitHub Issue**: https://github.com/madesroches/dev-skills/issues/27

## Overview

`implement`'s implementer can only finish the plan in full or report `BLOCKED:`. When the plan
turns out to be wrong against the real code, it has no sanctioned way to say so, so a deliberate
departure gets committed silently. `branch-review` cannot tell that departure from a mistake, `/pr`
can report the dropped step as incomplete, and the plan in `tasks/completed/` no longer describes
what was built. This change reuses the `## Decisions` convention as the channel back to the plan.
The implementer records each departure as an `Implementation:` line. `implement` relays those
lines, `branch-review` treats them as settled, `/pr` counts a step they record as done, and
`ship-issue` surfaces them in its summary. It also makes `implement`'s `BLOCKED:` report state
what is left in the working tree.

## Current State

- `skills/implement/SKILL.md:65-94`: the implementer prompt. Its only outcomes are full
  implementation or a `BLOCKED:` first line ("do not commit a partial implementation"). It says
  nothing about uncommitted edits left behind on `BLOCKED:`.
- `skills/implement/SKILL.md:96-104`: the Phase 2 report: on success, the SHA, a description,
  checks, and manual verification; on failure, `BLOCKED:` plus the blocker.
- `skills/branch-review/SKILL.md:22-27`: Phase 1 step 4 locates and reads the branch's plan, but
  only `## Manual Verification` is treated as settled (Phase 2, lines 40-46).
- `skills/design-review/SKILL.md:30-34`: the precedent for treating `## Decisions` entries as
  settled.
- `skills/branch-review-loop/SKILL.md:36` and `skills/implement-and-review/SKILL.md:105-108`
  describe the reviewer as reading the plan "for recorded verification decisions".
- `skills/pr/SKILL.md` Phase 3 step 3 checks the plan's steps against the commits and asks (in AFK
  mode, takes a default) when steps look incomplete.
- `skills/ship-issue/SKILL.md` Phase 5 summarises `implement`'s outcome. AFK item 7 source 5 picks
  up every `## Decisions` line the plan gained, capped at 10, so implementation departures can be
  cut by the cap.

## Design

**The bar** (stated once, in the implementer prompt). A departure the implementer makes so that
the plan works against the real code, and that still delivers what the plan's goal promises,
counts as a decision. Examples are a stale path, an interface shaped differently than the plan
assumed, or a step the code makes unnecessary. The implementer records such a departure and
continues. A departure that changes what is delivered (drops or alters user-visible behaviour the
plan promises) is `BLOCKED:`.

**Recording.** Each departure becomes one line in the plan's `## Decisions` section, prefixed
`Implementation:`. The implementer creates the section if it is missing, placing it after
`## Trade-offs` when that section exists and otherwise before `## Documentation`/`## Testing
Strategy`. The plan file is staged in the implementer's own commit. The return report gains a
`Decisions:` list (the lines written, or `none`).

**Relay.** `implement` Phase 2's success report adds the `Decisions:` list verbatim.

**Tree state on `BLOCKED:`.** The orchestrator, not the agent, establishes this, so the report is
accurate even when the agent misreports. When the implementer's reply begins `BLOCKED:`,
`implement` runs `git status --short` and appends it to the report. Any edits are left in place,
not restored, so the user can inspect them, and the report says so and names the files. This is
the conservative choice: restoring would destroy work, while leaving it costs one stash or
checkout. Preflight `BLOCKED:` paths touch nothing, so they need no status line.

**Consumers.**
- `branch-review` Phase 2 adds one paragraph mirroring `design-review`'s. It treats the plan's
  `## Decisions` entries as settled and does not raise a candidate whose fix moves the code back
  toward a plan step that a `## Decisions` entry records departing from. The exception is when the
  code under that decision causes a concrete failure (Phase 4's substantive bar).
- `branch-review-loop` line 36 and `implement-and-review` line 107: the reviewer reads the plan
  "for recorded decisions (`## Decisions`, `## Manual Verification`)".
- `pr` Phase 3 step 3: a step that a `## Decisions` entry records as dropped or changed counts as
  complete.
- `ship-issue` Phase 5: `implement`'s outcome includes its `Decisions:` list. AFK item 7 gains a
  source for those `Implementation:` lines, listed in full (they change what was built, so the
  user reads all of them), and source 5 excludes them so nothing is listed twice.

## Implementation Steps

1. `skills/implement/SKILL.md`
   - Implementer prompt: add a paragraph stating the bar and the recording rule above (prefix,
     section placement, staging the plan file with the commit). Extend `Return:` with the
     `Decisions:` list.
   - Phase 2 success bullet: add the `Decisions:` list. Failure bullet: when the implementer
     blocked, append `git status --short` output and state that edits were left in place.
     Phase 2 runs that command, so add a sentence there.
2. `skills/branch-review/SKILL.md`: Phase 1 step 4 last sentence names `## Decisions` alongside
   `## Manual Verification`. Add the settled-decisions paragraph at the top of Phase 2.
3. `skills/branch-review-loop/SKILL.md:36` and `skills/implement-and-review/SKILL.md:107`:
   reword "recorded verification decisions" as above.
4. `skills/pr/SKILL.md` Phase 3 step 3: add the `## Decisions` clause.
5. `skills/ship-issue/SKILL.md`: Phase 5 `implement` bullet adds the decisions. In AFK item 7,
   insert the new source after source 2 (`implement`'s `Implementation:` lines), renumber, exclude
   `Implementation:` lines from the plan-diff source, and update "sources 1-4 in full" and item
   5's source references to match.
6. `CLAUDE.md`: in the `## Decisions` convention bullet, add that the implementer writes
   `Implementation:` lines and `branch-review` treats entries as settled. In the `/implement`
   bullet, mention the `Decisions:` list and the `BLOCKED:` tree-state line.
7. `README.md`: update the `/implement` row only if its wording becomes inaccurate (it does not
   today, so expect no change).
8. `.claude-plugin/plugin.json` version `1.38.0`, with a `[1.38.0]` entry in `CHANGELOG.md`.
9. Run `python3 scripts/validate.py` and `python3 -m unittest scripts/test_validate.py`.

## Files to Modify

- `skills/implement/SKILL.md`
- `skills/branch-review/SKILL.md`
- `skills/branch-review-loop/SKILL.md`
- `skills/implement-and-review/SKILL.md`
- `skills/pr/SKILL.md`
- `skills/ship-issue/SKILL.md`
- `CLAUDE.md`, `CHANGELOG.md`, `.claude-plugin/plugin.json`

## Trade-offs

- **New `## Implementation Notes` section vs. reusing `## Decisions`.** A new section would need
  its own consumer rules everywhere. `## Decisions` already means "settled, do not re-argue",
  which is exactly the semantics required, and the `Implementation:` prefix keeps the lines
  distinguishable.
- **Restore the tree on `BLOCKED:` vs. leave it.** Leaving it is reversible, while restoring is
  not. The AFK stash already names the set-aside WIP.
- **`branch-review-loop` fixer recording its own declined fixes in `## Decisions`.** This is out
  of scope. The issue concerns the implementer's channel.

## Decisions

## Documentation

`CLAUDE.md` (step 6) and `CHANGELOG.md` (step 8). `README.md` describes `/implement` only at a
level this change does not contradict.

## Testing Strategy

The change is prose in skill prompts, with no callable logic to unit-test. `scripts/validate.py`
(frontmatter, version/CHANGELOG sync, allowed-tools coverage, qualified invocations, model
placeholders) and `scripts/test_validate.py` must pass. `implement`'s `allowed-tools` already
covers `Bash(git *)` for `git status`.

## Manual Verification

1. `grep -n "Implementation:" skills/implement/SKILL.md skills/ship-issue/SKILL.md CLAUDE.md`.
   Expect hits in the implementer prompt, AFK item 7, and the CLAUDE.md conventions. This is not
   automated because it is a one-off consistency check on prose.
2. `grep -rn "recorded verification decisions" skills/`. Expect no hits. Same reason.
