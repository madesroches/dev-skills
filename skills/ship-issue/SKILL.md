---
name: ship-issue
description: Take a GitHub issue or an existing plan through review, implementation, and a pull request in one autonomous chain
argument-hint: "<issue url or number | plan path> [start at plan hardening|implementation]"
allowed-tools: Skill, Task, Bash(git *), Bash(gh issue view *), Bash(mktemp *), Read, Edit, Write, AskUserQuestion
---

# Ship Issue — From Issue to Pull Request

Take the GitHub issue at `$ARGUMENTS` all the way to a pull request by sequencing the repo's
existing skills: write a design plan (`design`) and commit it, harden that plan
(`design-review-loop`), implement it (`implement`), review the result independently
(`branch-review-loop`), then finalize and open the PR (`pr`).

`$ARGUMENTS` may instead be the path to an **existing plan file** (`tasks/*.md`): that is **plan
mode** (see `## Plan mode`), which skips the issue fetch and the `design` stage and starts at plan
hardening (or at implementation, on request).

**Model tiers.** This skill names models by role. `{{coding}}` is the tier for well-specified,
mechanical work — pass `model: "sonnet"`. `{{thinking}}` is the tier for judgment — pass
`model: "opus"`. To run on other models, remap those aliases with Claude Code's
`ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_OPUS_MODEL`, or swap the two quoted
values for another alias (`sonnet`, `opus`, `haiku`, `fable`) here.

This skill is **connective tissue only**. It does not itself write the plan, review it,
implement code, or open the PR — each of those is delegated to the corresponding skill,
**invoked directly via the `Skill` tool** and run exactly as designed. The orchestrator's own
work is limited to preflight (fetch the issue, create the branch), one commit of the plan file,
and relaying each stage's outcome.

## Autonomy — run the whole chain without pausing

This chain is **autonomous end to end**. Once preflight succeeds, run every phase to completion in
one continuous pass, moving straight from each stage into the next **in the same turn** — do not
yield the turn to the user between phases. A brief summary of a stage's outcome is fine, but it
must be immediately followed by the next stage; it is never a place to stop and wait.

The **only** things that stop the chain are the hard blockers enumerated per phase: no issue
reference or plan path given, the issue can't be fetched, `design` produced **no plan file at all**,
`implement`'s implementer was **blocked**, or `pr`'s checks failed. Nothing else halts
it. In particular:

- **Open questions are not a stop condition.** `design` routinely lists open questions in its
  output — that is normal, and it does not mean the plan is incomplete. Resolving them is the job of
  the next stage: `design-review` treats every open question as a candidate to answer from the
  codebase, and the `design-review-loop` fixer folds those answers into the plan. Only the rare
  open question the code genuinely cannot settle is left in `## Open Questions` for the user. So do
  not stop, and do not ask the user to answer open questions, just because `design` surfaced them —
  hand them to Phase 2.
- The one exception is a genuine **hard requirement for the user's judgment** — a decision the
  chain cannot make on its own without risking wrong or destructive work (e.g. an irreversible
  action, or ambiguity that would send the whole implementation down the wrong path). Only then
  pause with `AskUserQuestion`. A routine open question or a plan the user might merely *prefer* to
  tweak does not qualify.

## Autonomous push — remind the user up front

The final phase (`pr`) pushes the branch, which is what lets CI run on the resulting PR. That push
can be gated by the permission layer: some repos' `CLAUDE.md` require a **direct, unambiguous
instruction to push**, and an autonomous chain on its own does not satisfy that — so the push (and
therefore CI) can stall even though every earlier stage succeeded. The skill cannot override that
gate, but the user can pre-authorize it simply by giving an explicit push instruction, which then
sits in context when `pr` reaches the push.

So **at the very start of the run** (Phase 0), check whether the user's invocation already carries
an explicit push instruction (e.g. "and push", "push and open the PR"). If it does, the chain is
fully autonomous through the PR — say nothing about it. If it does **not**, emit a one-line reminder
before proceeding: that the chain will run straight through, but the final push may be gated unless
they've explicitly asked for it, and that re-invoking with an explicit push instruction (e.g.
`/ship-issue <issue or plan path> — push and open the PR when done`) makes the whole run, push included,
autonomous. Then **continue the chain anyway without pausing** — do not wait for a reply. If the
push does end up gated at Phase 4, `pr` stops there with the branch and all commits intact, and the
user already knows why and how to avoid it next time.

## Why direct `Skill` invocation (and not read-as-text)

`ship-issue` needs **no deviation** from any of the five skills it chains — it wants each run
verbatim, following each skill's own supported inputs. So it invokes each one through the `Skill`
tool, passing `design-review-loop` and `branch-review-loop` a higher round cap and a `{{thinking}}`
reviewer request (Phases 2 and 3) and `implement` the plan path, the same way a user would —
arguments each skill's own Phase 0 already knows how to honor, not a change to its process. Each
invoked skill then executes its own preflight, its own `!`-prefixed commands, and its own
subagents natively. Because nothing is restated, any change to a sub-skill's process is inherited
automatically. Implementation and review are two separate invocations (`implement`, then
`branch-review-loop`) rather than the `implement-and-review` wrapper, so each runs one level
below this skill and the wrapper's instructions never sit in the orchestrator's context for the
whole review loop — this chain never restates any skill's logic at any level.

Every invocation uses the plugin-qualified name (`dev-skills:design`, never bare `design`). A bare
name can resolve to a Claude Code built-in command of the same name instead of this plugin's skill —
the built-in `/design` refuses model invocation, which stopped the chain at Phase 1.

## Roles

- **Orchestrator** — this skill, in the main context. Sequences the five sub-skills, does the
  git/`gh` connective work, commits the plan once, and writes the final summary. It does not
  design, review, implement, or open the PR itself.
- **`design`** — invoked with the issue reference (not run in plan mode). Researches the codebase and writes the plan
  document. Produces no code.
- **`design-review-loop`** — invoked with the plan path, a round cap of 10 (double its own
  default), and a request for the `{{thinking}}` tier for its reviewer. Autonomously reviews and fixes the plan until it converges, committing each round,
  then clears its own leftovers in a final pass.
- **`implement`** — invoked with the plan path. Implements the plan on the `{{coding}}` tier and
  commits; ends with a report that begins `BLOCKED:` on failure.
- **`branch-review-loop`** — invoked with `<base>`, a round cap of 10, and a request for the
  `{{thinking}}` tier for its reviewer. Reviews, fixes, and finalizes the implementation.
- **`pr`** — invoked with no arguments. Runs lints/tests, moves the plan to `tasks/completed/`,
  updates the changelog, pushes, and opens the PR.

## Process

### Phase 0: Preflight

1. **Input resolution.** First strip the `— AFK mode` text and any push instruction from
   `$ARGUMENTS`. If the arguments requested `AFK mode` (e.g. `<issue> — AFK mode`), the overrides
   in `## AFK mode` below apply; it is off by default. Then, on the remaining text:
   1. If it contains a path to an existing file (`tasks/*.md`, checked with `Read` of the path),
      this is **plan mode**: `<plan path>` is that file, and any remaining text is a stage hint.
      The overrides in `## Plan mode` below apply.
   2. Else if it looks like a GitHub issue reference (a full issue URL or an issue number), this is
      **issue mode** — the process below exactly as written.
   3. Else (missing or unrecognized), say that the accepted forms are an issue URL/number or a
      path to an existing plan file, and stop — do not invent an issue, and do not scan `tasks/`
      for a plan.
   Then apply the **Autonomous push** check above: if the invocation carries no explicit push
   instruction, emit the one-line reminder now, before proceeding — and continue without pausing.
2. (Issue mode; plan mode skips this step.) Confirm the issue exists and capture its metadata:
   `gh issue view <issue> --json number,title,url`. If the command fails (bad number, wrong repo,
   not authenticated), report the error and stop. Keep the issue's **number**, **title**, and
   **url** — they are used for the branch slug, the plan's issue link, and the plan commit subject.
3. Resolve the repo's base branch: `git symbolic-ref --short refs/remotes/origin/HEAD`, stripping
   the `origin/` prefix; if that fails (no remote HEAD configured), fall back to `main`. Use this
   as `<base>`.
4. `git status --short` — downstream skills commit as they go, so the tree should be clean first.
   If there are uncommitted changes, show that output to the user and ask with AskUserQuestion
   whether to commit them as a baseline or stop — they may be unrelated WIP the user does not want
   swept into this run's history. If they choose to stop, stop here, before any branch is created
   or switched — the tree is left exactly as found. Otherwise continue.
5. Check the current branch: `git branch --show-current`. If it is `<base>`, or empty (detached
   HEAD — `--show-current` prints nothing there, which would otherwise be mistaken for "already on
   a feature branch"), create a feature branch now so that every downstream commit lands on it and
   not on `<base>`. Derive a slug from the issue: `<number>-<title-slug>`, where `<title-slug>` is
   the title lowercased, non-alphanumeric runs collapsed to single hyphens, leading/trailing
   hyphens trimmed, and truncated to a reasonable length (e.g. `142-add-zoom-buttons`). Run
   `git checkout -b <slug>`. If the current branch is already something other than `<base>` and not
   detached, check that it plausibly belongs to this issue: does the branch name contain the
   issue number? If it does, skip branch creation and work on it directly. If it does not, ask
   with AskUserQuestion (this is preflight — the no-pausing rule applies only once the chain is
   running) whether to (a) continue on the current branch anyway, (b) create the issue's feature
   branch off `<base>` (`git checkout -b <slug> <base>`; plan mode: off the current HEAD instead if the plan file is tracked here but absent on `<base>`) and work there, or (c) stop — otherwise
   the whole chain (plan, review rounds, implementation, PR) could silently pile onto a branch
   made for unrelated work.
6. If step 4 called for a baseline commit, make it now, on top of the branch from step 5: stage by
   explicit path from the `git status --short` output — tracked and untracked alike — never
   `git add -A`. Run as two separate calls: `git add <file> [<file> ...]`, then
   `git commit -m "ship-issue: baseline"`.
7. Mint a unique scratch path for the plan commit message (the issue title may contain quotes or
   other shell metacharacters, so the message is written to a file and committed with `-F` rather
   than passed inline):
   !`mktemp -u -t ship-issue-plan-commit-msg.XXXXXX`
   Use this exact path as `<plan commit msg path>`.

### Phase 1: Design the plan, then commit it

(Plan mode: steps 1-3 are skipped and step 4 is conditional — see `## Plan mode`.)

1. Invoke the `dev-skills:design` skill via the `Skill` tool, passing the **issue reference** (`$ARGUMENTS`)
   as its arguments. Let it fetch the issue and write the plan; do not pre-empt its research.
2. Capture the plan file path from `design`'s output (its Phase 5 reports the path). A plan that
   lists **open questions** is still a complete plan — `design` surfaces open questions as a normal
   part of its Phase 5 output, and they are resolved downstream by `design-review-loop`, the
   implementer, and the code review, not by pausing here. Open questions are **not** a stop condition, and are
   never a reason to ask the user anything at this point. Stop **only** if `design` produced no plan
   file at all — e.g. it could not fetch the issue or was otherwise hard-blocked — in which case
   relay that and **stop**. Do not fabricate a plan path, and otherwise proceed immediately to
   step 3 without yielding the turn.
3. **Record the issue link in the plan** so the downstream `pr` skill can auto-link it. Read the
   plan file. If it does not already contain a `**GitHub Issue**:` line near the top, insert one
   in the plan's header — on its own line just below the `# <Title> Plan` heading — using the
   issue **url** from Phase 0, e.g. `**GitHub Issue**: https://github.com/owner/repo/issues/142`.
   If such a line is already present, leave it.
4. Commit the plan file:
   - Compose a commit message — subject: `Add design plan for #<number>: <title>` (truncate to
     ≤ 72 chars); body optional. Write it to `<plan commit msg path>` with the **Write** tool.
   - `git add <plan path>` by explicit path — the plan file, plus the `tasks/<slug>_mockups/`
     folder if `design` produced one (otherwise it stays untracked and trips the dirty-tree
     prompt downstream).
   - `git commit -F <plan commit msg path>`.
   - **No AI attribution** — no `Co-Authored-By` line, no agent credit.
   Run `git add` and `git commit` as separate calls.

### Phase 2: Harden the plan

(Plan mode with the `start at implementation` hint: skip this phase.)

Invoke the `dev-skills:design-review-loop` skill via the `Skill` tool, passing the **plan path** followed by
an instruction to use a round cap of **10** instead of its own default of 5 (e.g. `<plan path> —
use a round cap of 10 and the {{thinking}} tier for the reviewer`) — that skill's own Phase 0
already supports a user-specified cap and reviewer model, so this is not a deviation from its
process, just arguments it's designed to take. The reviewer request works regardless of the
session model, so the plan is reviewed on the strong tier even when `design` authored it on a
cheaper one. It runs autonomously,
committing after each fix round, terminates on its own (clean / nothing fixable / round cap /
non-convergence / oscillation-accretion / growth / reviewer failure), and then clears whatever it left unresolved in
its own finalize pass. Note its reported outcome for the final summary — including the plan-size
trajectory it reports, since a growth or accretion stop means the plan was inflating rather than
converging — then continue regardless. Anything its finalize pass left unfixed, plus any
`needs user decision` open questions and any fixes it flagged as `requires user judgment`, is
carried forward, not stopped on: the implementation stage and its review pass can still surface
what matters.

### Phase 3: Implement, then independently review

1. Invoke the `dev-skills:implement` skill via the `Skill` tool, passing the **plan path** as its
   arguments. Its own preflight will find an existing feature branch (created in Phase 0) and a
   clean tree (the review loop committed its rounds), so it implements in place. It implements
   the plan on the `{{coding}}` tier, commits, and ends with a report. If that report begins
   `BLOCKED:` (could not complete the plan, or failing checks it could not resolve), relay that
   and **stop** — do not review or open a PR for an incomplete implementation. Otherwise keep its
   report (implementer commit, checks, manual-verification status, decisions) and continue.
2. Invoke the `dev-skills:branch-review-loop` skill via the `Skill` tool, passing `<base>` (from
   Phase 0), a round cap of 10, and a request to use the `{{thinking}}` tier for the reviewer
   (e.g. `<base> — use the {{thinking}} tier for the reviewer and a round cap of 10`). It reviews,
   fixes, and finalizes on its own. Note its outcome (convergence status, finalize commit) and
   continue.

### Phase 4: Open the pull request

Invoke the `dev-skills:pr` skill via the `Skill` tool with **no arguments**. It runs the project's
lints/tests for the changed areas, moves the plan to `tasks/completed/`, updates the changelog,
pushes the branch, and opens the PR — discovering the issue to link from the `**GitHub Issue**:`
line added in Phase 1.

If `pr` stops before creating the PR (e.g. a lint or test failure — it does not open a PR on a
failing check), relay exactly what it reported needs fixing and **stop** at this phase. The branch
and all commits are intact; the user (or a follow-up run) can fix and re-run `/pr`.

### Phase 5: Final summary

Report the whole chain concisely:
- The issue (number + title) and the branch it was shipped on (plan mode: the plan path and
  `<plan baseline>` instead of the issue).
- The plan file path and its commit.
- `design-review-loop`'s outcome (converged, or which stopping condition fired), the plan-size
  trajectory it reported, what its finalize pass cleared, and anything it left for the user —
  both `needs user decision` open questions and fixes it flagged `requires user judgment`.
- `implement`'s outcome (implementer commit, checks, manual-verification status, its `Decisions:`
  list — or the blocker it stopped on) and `branch-review-loop`'s outcome (convergence status, the
  loop's finalize commit).
- If either review loop reported that verification ran in-line (no subagents available), repeat that note.
- The PR URL, or the phase at which the chain stopped and why.
- AFK mode only: `babysit-pr`'s outcome — CI green, or the stop it ended on and any check still red.

## AFK mode

Off by default. When the invocation requests it (`AFK mode`), the user is assumed away: never
prompt; wherever the chain would ask, take the stated default and record it as a decision. These
overrides apply on top of the process above, and they override the prose saying the orchestrator
only does preflight, one plan commit, and relaying (Roles; Notes: "the one commit this skill
makes", "no per-skill deviation").

1. **Preflight never asks.**
   - Dirty tree (Phase 0 step 4): run `git stash push -u -m "ship-auto: WIP set aside"` instead
     of asking. This keeps unrelated WIP out of the PR; the user can restore it with
     `git stash pop`. Skip step 6's baseline commit.
   - Branch mismatch (Phase 0 step 5): take option (b), creating the issue's feature branch off
     `<base>` (plan mode: off the current HEAD when the plan is committed only on the current
     branch — see `## Plan mode` item 2).
   - The **Autonomy** section's "hard requirement for the user's judgment" exception is disabled.
     Take the most conservative option instead, and note the choice as it is made.
   - The **Autonomous push** reminder is still emitted at the start, without pausing.
2. **Plan loop.** Phase 2 invokes `dev-skills:autonomous-design-review-loop` with the plan path, in place of
   `design-review-loop` with a cap of 10 (it still requests the `{{thinking}}` reviewer). Phase 1 passes `design` only the issue reference, with
   the `— AFK mode` text stripped from its arguments. Phase 2's outcome list drops round cap,
   oscillation-accretion, and growth, and adds escalation.
3. **Decision pass (new step at the end of Phase 2).** If the loop left any `needs user decision`
   questions or `requires user judgment` fixes, or its finalize pass deliberately left issues
   unfixed because they needed a decision, spawn one `Task` agent (`general-purpose`, session
   model) with the plan path and those items. It must:
   - Resolve each one by choosing the most conservative option that still satisfies the issue. For
     a `requires user judgment` fix, that means applying or declining it.
   - Record each resolution as one line in the plan's `## Decisions` section (create the section
     if the plan lacks one), prefixed `AFK:`, and remove each resolved question from
     `## Open Questions`.
   - Return the lines it wrote.

   The orchestrator commits the plan with the same `-F` protocol as Phase 1 step 4, with the
   subject `Record AFK decisions for #<number>` (plan mode: `Record AFK decisions for <title>`).
   In plan mode with `start at implementation`, this pass is skipped.
4. **Implementation.** Phase 3 step 1 passes `implement` the plan path (it has no mode argument;
   AFK has already cleaned the tree), and step 2 invokes `dev-skills:autonomous-branch-review-loop`
   with `<base> — use the {{thinking}} tier for the reviewer` (no round cap) in place of
   `branch-review-loop`.
5. **PR.** Phase 4 passes `pr` `AFK mode` followed by the Decisions taken list gathered so far (item
   7's sources 1-4 and 6, with the same cap on source 6), so the PR body's `## Decisions taken`
   section shows it alongside `pr`'s own defaults.
6. **Babysit CI (new step between Phase 4 and the final summary).** Once `pr` has pushed the branch and opened the PR,
   invoke the `dev-skills:babysit-pr` skill via the `Skill` tool with the PR URL. It watches CI and dispatches
   a `{{coding}}` fixer agent for any failing check, committing and pushing each fix. Its outcome never
   hard-stops the chain — note it (green, or which stop it ended on and any check still red) for
   the report. If `pr` stopped before creating a PR, skip this step.
7. **Decisions report (in the Phase 5 final summary).** The final summary leads with a **Decisions taken** list. It also
   runs when the chain hard-stops, listing the decisions taken up to that point. The list is
   gathered from these sources, in this priority order:
   1. The preflight defaults taken: stash and branch choice, plus the stash name so the user can
      restore it, and each conservative-option choice noted in place of a user-judgment stop.
   2. The decision pass's `AFK:` lines.
   3. `implement`'s `Implementation:` lines (its `Decisions:` list).
   4. Every non-clean loop outcome: findings closed by an unreviewed finalize pass, and anything
      left unfixed.
   5. `pr`'s `Decisions taken (AFK mode):` list.
   6. The other `## Decisions` lines the plan gained during the run, excluding `Implementation:`
      lines (source 3). Read the plan at whichever
      path it currently has (`tasks/` or `tasks/completed/`, since `pr` moves it), and find the
      added lines with `git diff -M <plan commit>..HEAD` over both paths (plan mode:
      `<plan baseline>` in place of `<plan commit>`).

   List sources 1-5 in full (the `Implementation:` lines change what was built, so the user reads
   all of them). Cap source 6 at 10 lines; if entries were cut, end with a pointer to
   the plan's `## Decisions` section, the only place the full record of source 6 lives.
8. **Never merge.** The chain never merges a PR, enables auto-merge, or approves one; merging
   happens only when the user asks, and in this plugin only through `ship-batch`,
   when its launch-dialog Merge option is picked.

## Plan mode

Enabled when Phase 0 step 1 resolves the arguments to an existing plan file. It skips the issue
fetch and the `design` stage and starts at plan hardening. These overrides apply on top of the
process above, and combine with AFK mode.

**Stage hints** (the text left after the plan path): `start at plan hardening` (default) and
`start at implementation`, which skips Phase 2 and the AFK decision pass — the plan is assumed
already hardened. Unrecognized hint text is ignored.

1. **Title.** Phase 0 step 2 is skipped (no `gh issue view`). `<title>` is the plan's first `# `
   heading with a trailing ` Plan` removed; there is no issue number or url.
2. **Branch.** Phase 0 step 5's slug is derived from the plan filename: the basename with
   `_plan.md` or `.md` stripped and `_` turned into `-`, then slugged by the same rules. The
   "branch name contains the issue number" check becomes "branch name contains the slug"; AFK
   branch mismatch still takes option (b). Exception: if the plan file is tracked on the current
   branch but absent on `<base>` (committed only here), option (b) branches off the current HEAD
   (`git checkout -b <slug>`) instead of off `<base>`, so the plan comes along.
3. **Dirty tree.** In Phase 0 step 4 the plan file itself is not "unrelated WIP": exclude it from
   the prompt and from the AFK stash.
4. **Phase 1.** Steps 1-3 (`design` and the `**GitHub Issue**:` injection) are skipped. Step 4
   (commit) runs only if the plan file is untracked or modified: commit it with the Phase 1
   step 4 protocol, subject `Add design plan: <title>` (≤ 72 chars). Otherwise there is nothing to
   commit. Either way, record HEAD after Phase 1 (the plan commit if one was made, else the
   current tip) as `<plan baseline>`; it stands in for `<plan commit>` in the AFK decisions
   report and in the Phase 5 summary. (An untracked plan would otherwise trip the dirty-tree
   check in downstream skills.)
5. **Commit subjects.** Wherever a subject uses `#<number>`, plan mode uses `<title>`.
6. **Phases 4-5.** If the plan has no `**GitHub Issue**:` line, `pr` runs its own issue search and
   then prompts (AFK: opens without a link); if it has one, `pr` links it as usual. Non-AFK plan
   mode accepts `pr`'s own prompt rather than suppressing it.

## Notes

- **Branch up front.** Creating the feature branch in Phase 0 is what keeps the plan commit, every
  review-loop round, and the implementation on one branch. Do not defer branch creation to
  `implement` — by then the plan and review commits would already have landed on
  `<base>`.
- **Fail-stop between stages, but only on hard blockers.** Stop and hand back only if `design`
  produced no plan file at all, if `implement`'s implementer was blocked, or if `pr`'s
  checks failed — never carry a broken chain forward into a PR. Everything short of those (open
  questions, minor review findings, non-clean loop stops) is carried forward, not stopped on. See
  **Autonomy** above.
- **No AI attribution** on the one commit this skill makes (the plan commit) — and the sub-skills
  already enforce the same for every commit they make.
- **No restated logic.** Every stage is a direct `Skill` invocation with no per-skill deviation,
  so a change to any of `design`, `design-review-loop`, `implement`, `branch-review-loop`, or `pr`
  is inherited here automatically. Splitting implementation from review (rather than invoking
  `implement-and-review`) keeps each stage one level below this skill; see **Why direct `Skill`
  invocation** above.
