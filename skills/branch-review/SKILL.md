---
name: branch-review
description: Code review the current branch with verified issues only
argument-hint: "[base-branch]"
allowed-tools: Bash(git log *), Bash(git diff *), Bash(git symbolic-ref *), Edit, Read, Glob, Grep, Write, Task
---

# Code Review — Verified Issues Only

Review the current branch against `$ARGUMENTS`. If no base is given, use the repo's default
branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, stripping the `origin/` prefix;
fall back to `main` if no remote HEAD is configured).

## Process

### Phase 1: Gather context

1. `git log --oneline <base>..HEAD` — list commits
2. `git diff <base>...HEAD --stat` — file summary
3. `git diff <base>...HEAD` — full diff (three-dot: diffs from the merge-base, so commits that
   landed on `<base>` after the branch point don't pollute the review)
4. Locate this branch's plan. If the file summary includes a plan file under `tasks/` or
   `tasks/completed/`, that is it. Otherwise — the plan may have been committed on `<base>` before
   the branch point, so it never shows up in the diff — get the current branch name
   (`git symbolic-ref --short HEAD`) and look for a file in `tasks/` or `tasks/completed/` whose
   slug matches it. Read whichever plan you find. Its `## Manual Verification` section records
   which checks were deliberately left unautomated, and its `## Decisions` section records
   outcomes settled after authoring, including the implementer's `Implementation:` departures;
   Phase 2 treats both as settled

### Phase 2: Identify candidate issues

The plan's `## Decisions` entries are settled. Do not raise a candidate whose fix moves the code
back toward a plan step that a `## Decisions` entry records departing from — unless the code under
that decision causes a concrete failure (Phase 4's substantive bar).

Scan the diff for potential problems:
- Bugs, logic errors, race conditions
- Duplicated patterns that should be extracted
- Missing error handling at system boundaries
- Type safety holes (unsafe casts, type assertions, unchecked conversions)
- Stale or missing dependency declarations (e.g. React hook dependency arrays, cache invalidation keys)
- Security concerns (injection, XSS, secrets)
- API design issues (confusing interfaces, leaky abstractions)
- Performance implications (N+1 queries, repeated work in hot paths, unbounded growth — e.g. unnecessary re-renders in UI code)
- Test coverage gaps (new code without tests, existing tests invalidated by changes) — except
  where the branch's plan file has a `## Manual Verification` entry covering the changed behavior,
  which is a recorded decision not to automate that check. What *is* a candidate for such an
  entry: the diff has moved past it (its command, flag, or expected output no longer matches what
  the code does), the behavior turns out to be reachable by a unit test after all, or its failure
  would be silent (data corruption, auth/permissions, money, migrations, concurrency) — nobody
  notices that class of breakage by running the thing
- Tests that don't earn their cost — tests are not free (CI time, flakiness, fixture and
  maintenance burden), so a heavyweight test has to buy something a cheap one can't. Treat each
  as a candidate: a live DB, real network call, real service, or container-backed test for logic
  a unit test would cover fully; an integration test whose assertions only exercise pure
  functions; a new test that duplicates coverage an existing test already provides; a test that
  asserts its own mocks rather than real behavior; heavyweight fixtures or harnesses added for a
  change that doesn't touch the dependency they exist to exercise. A test that pins a bug seen in
  the wild is **exempt**, down to the tier that actually reproduces that bug
- Project convention violations (naming, patterns, style inconsistent with surrounding code)
- Documentation gaps — public APIs, config options, CLI flags, or behavior changed by the diff
  that existing docs (READMEs, guides) still describe the old way, or new user-facing surface
  with no docs at all
- Suppressed lints introduced by the diff (Rust `#[allow(clippy::...)]` / `#[expect(clippy::...)]`, and equivalent suppressions in other linters) — treat each as a candidate: the underlying lint may be flagging a real concern that should be fixed rather than silenced

For each candidate, write a one-line summary and note which files/lines are involved.

### Phase 3: Verify candidates (parallel)

Launch verification agents in parallel using the Task tool with `subagent_type: "Explore"`. If the
`Task` tool is unavailable, verify each candidate yourself against the same checklist and end the
Phase 4 report with the line `Verification ran in-line: no subagents available.`

**Grouping strategy:**
- Group candidates that share the same file(s) into a single agent
- Each agent handles one group of related candidates
- If there are 3 or fewer total candidates, verify them all in a single agent instead of parallelizing

**Each agent prompt must include:**
1. The candidate issue(s) to verify — summary, file paths, and line numbers
2. The relevant section of the diff for context
3. The verification checklist:
   - Can the problematic state actually be reached? Trace callers and data flow.
   - Does the type system, framework, or UI prevent the scenario? Check type constraints, validated inputs, and (in UI code) component props and select options.
   - Is there existing handling elsewhere that covers this case?
   - Is the "missing" code actually unnecessary given the guarantees of the framework or surrounding code?
   - For a documentation candidate: does a relevant doc file exist, does it cover the changed
     area, and does the diff actually make it inaccurate (or introduce user-facing surface it
     should cover)?
   - For a test-cost candidate: ask what the cheap test would fail to catch. Confirm it only if
     the expensive dependency is genuinely unnecessary — the assertions never depend on real
     schema, migration, driver, serialization, wire-format, or transaction behavior — **and** a
     cheaper seam already exists in this repo (an existing fake, in-memory adapter, or unit-test
     fixture pattern for the same area; go read the neighbouring tests to check). Name the
     cheaper test that should replace it. Dismiss it as a false positive when the real dependency
     is itself the thing under test, when the test pins a bug the project actually hit in the wild
     (check the branch's plan, any issue it links, and `git log` for the fix — a regression test
     for a bug that really occurred earns its cost, and stepping it down to a tier that no longer
     reproduces the bug is not a cheaper test but a dead one), or when no cheaper seam exists and
     building one would cost more than the test saves.
   - For a manual-verification candidate: read the plan entry against the diff. Confirm it when
     the entry's command or flag no longer exists or its expected output contradicts what the code
     now does, when the changed behavior is callable with constructed inputs (name the unit test
     that should cover it), or when the failure would be silent. Dismiss it as a false positive
     when the entry still exercises the changed behavior and breakage would be immediately visible
     to the next person who runs the command.
   - For a suppressed lint (e.g. `#[allow(clippy::...)]` / `#[expect(clippy::...)]`): what exactly does that lint flag, and does it point to a real concern in this code? Confirm it only if the suppression hides a genuine problem that should be fixed instead — read the annotated code and judge whether the fix is warranted. Dismiss it as a false positive when the suppression is justified (intentional, idiomatic, or the lint is a genuine false positive here), especially if a nearby comment explains why.
4. Instructions to return a verdict for each candidate: **confirmed** or **false positive**, with a one-line explanation

Launch all agents in a single message so they run concurrently. Collect all results before proceeding.

Verifier agents run in the background: launching one returns immediately, and its verdict arrives later as a notification. That is not a result, and you cannot block on it — the only way to receive a verdict is to end your turn and be woken. So while any verifier is still pending, end your turn with only `WAITING: <n> verifier(s) pending` — no draft findings, no partial list. Write the Phase 4 output once, after every verdict is back.

### Phase 4: Report

Classify each confirmed issue by severity:

- **substantive** — the issue's `why` names the concrete failure it causes: the input or state
  and the wrong outcome it leads to (a crash, wrong result, data loss, security hole, broken
  build, or an unhandled case real use reaches)
- **trivial** — everything else. That includes an issue whose failure is hypothetical, needs
  input the code cannot receive, or changes no outcome, and style, naming, formatting,
  consistency, or hardening without a named failure

Default landing for the Phase 2 categories, applied when no concrete failure can be named (any
category becomes substantive when its `why` names one):

- Bugs, logic and race errors, missing error handling, type safety holes, stale dependency
  declarations, security concerns: substantive when the failure is named, which a verified
  instance normally allows. A purely defensive variant is trivial.
- Performance: substantive when it names the input scale and the outcome (unbounded growth, a
  timeout); otherwise trivial.
- Duplicated patterns, API design issues, project convention violations, suppressed lints:
  trivial.
- Documentation: a doc that now describes behavior the diff removed or changed is substantive,
  because a reader following it fails. Missing docs for new surface and doc wording are trivial.
- Tests: existing tests the diff breaks (a broken build), new behavior in the silent-failure
  class (data corruption, auth/permissions, money, migrations, concurrency) left without an
  automated test, and a `## Manual Verification` entry the diff has moved past are substantive.
  Other coverage gaps, a manual entry a unit test should own, and test-cost findings are trivial.

Output a concise list of **confirmed issues only**. For each, report:

- `severity`: substantive or trivial
- `summary`: one line
- `location`: file and line reference
- `why`: what you verified that makes it a real problem; for a substantive issue, the concrete failure
- `fix`: the suggested fix in one sentence

At the end, note how many candidates were dismissed as false positives (no need to list them individually unless the user asks).

This structured format is the skill's output contract: callers that run Phases 1–4
programmatically (e.g. `branch-review-loop`) consume these fields as-is — keep the field names
and severity definitions stable.

### Phase 5: Act on results

If there are confirmed issues, first output the full Phase 4 report so the user sees every
confirmed issue — severity, summary, location, why, and suggested fix — and only then ask whether
they want the fixes applied. Never ask before the report is on screen, and never bury the issue
list inside the question itself.

If yes, apply fixes for all confirmed issues directly in the code. For each fix, explain what you're changing and why before editing.
