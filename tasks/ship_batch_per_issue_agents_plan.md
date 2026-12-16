# Ship Batch Per-Issue Agents Plan

**GitHub Issue**: https://github.com/madesroches/dev-skills/issues/34

## Overview
`/ship-batch` runs each issue's whole `ship-auto` chain inline in the main session, so ten issues'
transcripts pile into one context, earlier issues' research leaks into later ones, and the user
cannot see or stop one issue on its own. Add a **per-issue agent mode**: the batch starts one agent
per issue that runs `dev-skills:ship-auto` and returns its final summary, so the main session holds
only per-issue summaries. The mode is picked at launch by a capability probe — per-issue agents only
where a subagent can both start subagents and invoke skills, today's in-session mode everywhere
else, so no harness loses the stages' verification fan-out.

## Current State
- `skills/ship-batch/SKILL.md`: intro paragraph ("Each issue runs by invoking `dev-skills:ship-auto`
  via the `Skill` tool **in this session**…", warns above 10 issues); Phase 1 step 5 **Ship** invokes
  `ship-auto` via `Skill`; step 6 **Record** reads the fields from `ship-auto`'s final summary;
  Notes: "spawns no agents of its own". `allowed-tools` lacks `Task`.
- `tasks/completed/ship_batch_plan.md` `## Trade-offs` rejected option (b) because it "silently
  loses fan-out wherever an agent cannot start subagents"; `## Decisions` has "Option (a) is the
  default and only mode; no per-issue-agent mode is offered."
- `README.md:23` (table row) and `README.md:48` (compose paragraph) describe `/ship-batch` without
  a mode; `CLAUDE.md:51` says "option (a): no extra nesting…".
- `branch-review`/`design-review` already end their report with
  `Verification ran in-line: no subagents available.` when `Task` is missing, and `ship-batch`
  Phase 1 step 6 / Phase 3 already record and report it by PR.
- Plugin version `1.39.0`.

## Design

All changes are to `skills/ship-batch/SKILL.md` unless stated.

### Frontmatter
- `allowed-tools`: add `Task`.
- `argument-hint`: add `[— per-issue agents | — in-session]`.

### Mode selection (new Phase 0 step, after the clean-tree check)
- Arguments `per-issue agents` / `in-session` force the mode; no probe runs.
- Otherwise **probe**: start one `Task` agent (`general-purpose`, no `model` override) with the
  prompt: "Do not do any work. Reply with exactly two lines: `agents: yes` if your own toolset
  includes a tool that starts subagents (`Task` or `agent`), else `agents: no`; and `skill: yes` if
  it includes the `Skill` tool, else `skill: no`." Mode is **per-issue agents** only when both read
  `yes`. Any other reply, a failed probe, or `Task` unavailable in the main session →
  **in-session**.
- The mode is not saved to `ship-batch.json` and adds no dialog question: the probe answers it
  every launch, and the argument covers overrides.
- The Phase 0 printout step states the mode and why (`probe`/`argument`). The over-10-issues
  context warning applies only to in-session mode.

### Phase 1 step 5 **Ship**, by mode
- **in-session**: unchanged.
- **per-issue agents**: start one `Task` agent (`general-purpose`, no `model` override, so the
  per-issue chain runs on the session model as `ship-auto` already expects) per issue, one at a time
  — wait for it to finish before step 6. Prompt: invoke `dev-skills:ship-auto` via the `Skill` tool
  with `<issue>` plus any push instruction; the orchestrator has already synced `<base>` and owns
  merging. While waiting on its own subagents the agent's interim turns send only
  `WAITING: <stage>`; its final reply begins with the exact first line `SHIP SUMMARY` followed by
  `ship-auto`'s final summary verbatim. Steps 1-4 and the merge queue stay in the orchestrator,
  because they assume the single shared working tree.
- The orchestrator acts only on the message beginning `SHIP SUMMARY` (same tolerance as the loops'
  FINAL REPORT) and starts no next-issue step until that message or the agent's completion arrives.
  If the agent completes without it, record the issue as `not shipped: agent failed` with what it
  returned and continue; no re-spawn, since a re-run would re-ship onto a partly-used branch.

Issues still run strictly one at a time in both modes; parallel runs would need worktrees and are
out of scope.

### Record and report
- Step 6 is unchanged (it already reads the in-line-verification note). In per-issue agent mode
  that note means the fan-out degraded after all, so Phase 3 lists such notes **first**, above the
  table, instead of below it.
- Phase 3 report's first line names the mode used.

### Notes
Replace "spawns no agents of its own" with: holds no per-issue logic; the only agents it starts are
the mode probe and, in per-issue agent mode, one agent per issue.

### Model tier
The per-issue agent and probe pass no `model`, so `ship-batch` uses no tier placeholder and carries
no tier declaration; `scripts/validate.py` check 7 needs no change.

## Implementation Steps
1. `skills/ship-batch/SKILL.md`: frontmatter, intro paragraph (describe both modes), Arguments
   (`per-issue agents` / `in-session`), new Phase 0 mode step + printout, Phase 1 step 5, Phase 3,
   Notes — per Design. Also edit Phase 1 step 7 ("same turn … never a reason to stop or wait"):
   in per-issue mode, waiting for the agent's `SHIP SUMMARY` is not a stop; the orchestrator ends its
   turn while the agent runs (only a short `WAITING: #<issue>` line), and on `SHIP SUMMARY` carries
   on with step 6 and the next issue in that same turn.
2. `tasks/completed/ship_batch_plan.md` `## Decisions`: add below the option (a) line
   `- 2026-12-15: superseded by issue #34 — per-issue agent mode is the default where a probe shows agents can start subagents; option (a) remains the fallback.`
3. `README.md:23` row: mention each issue runs in its own agent where the harness allows nested
   agents. `README.md:48`: no change needed unless it names the mode.
4. `CLAUDE.md:51` bullet: describe the probe-selected mode (per-issue agents where subagents can
   nest, else in-session option (a)), and the `per-issue agents`/`in-session` override.
5. `.claude-plugin/plugin.json` → `1.40.0` (description unchanged, so `marketplace.json` untouched);
   `CHANGELOG.md` `## [1.40.0] - <date>` entry.
6. Run `python3 scripts/validate.py` and `python3 scripts/test_validate.py`.

## Files to Modify
- `skills/ship-batch/SKILL.md`
- `tasks/completed/ship_batch_plan.md`
- `README.md`, `CLAUDE.md`, `CHANGELOG.md`, `.claude-plugin/plugin.json`

## Trade-offs
- **Probe vs. argument/dialog only.** The issue prefers a capability check; a probe costs one tiny
  agent per launch and is right by construction, while a remembered setting can go stale when the
  same repo is used from a different harness. The argument stays as an override.
- **Probe asks for both an agent-start tool and `Skill`.** A per-issue agent without `Skill` cannot
  run `ship-auto` at all; checking only nesting would pick a mode that fails on the first issue.
- **Default per-issue agents where possible.** Context isolation and per-issue control are the
  issue's point; the probe checks one level only, so any deeper fan-out loss shows up as the
  in-line-verification note rather than being prevented.

## Decisions

## Documentation
README `/ship-batch` row, CLAUDE.md `/ship-batch` bullet, the superseding Decisions line in the
completed ship-batch plan, CHANGELOG.

## Testing Strategy
- `scripts/validate.py` (CI) covers `Task` declared in `allowed-tools` now that the body uses it,
  qualified `dev-skills:ship-auto` invocations, version ↔ CHANGELOG, and no tier names.
- `scripts/test_validate.py` unchanged; no validate logic changes. The skill body is prompt text
  with no callable logic.

## Open Questions
- requires user judgment: whether to apply the proposed fix for per-issue agent mode relying on a
  subagent calling the `Skill` tool (Design › Mode selection / Phase 1 step 5). In Fontaine a
  `worker` subagent's toolset has no `Skill` tool and in Claude Code subagents cannot nest, so the
  probe would select in-session everywhere today and the new mode is unreachable. Proposed fix:
  either have the per-issue agent read ship-auto's SKILL.md (and transitively the chained skills,
  including `!` injections) by absolute path as the loops do for their reviewer, or keep the mode
  gated to a harness that gives nesting-capable agents the `Skill` tool and adjust the probe and
  Manual Verification step 1 accordingly.

## Manual Verification
Mode selection and per-issue agents run a real harness and model; a wrong mode is printed at launch
and in the report, so a failure is visible, not silent.
1. In a harness whose subagents have both an agent-start tool and `Skill`, run
   `/dev-skills:ship-batch <n1> <n2>` in a scratch repo (Fontaine qualifies only if the open question
   about the `Skill` tool is resolved in its favour). Expected: printout says
   `per-issue agents (probe)`; each issue appears as its own agent; the report contains two
   summaries and no `Verification ran in-line` note.
2. In Claude Code, the same command. Expected: `in-session (probe)`, behavior as in 1.39.0.
3. In Fontaine, `/dev-skills:ship-batch <n1> — in-session`. Expected: `in-session (argument)`, no
   probe agent started.
