---
name: design-review-loop
description: Iteratively review and fix a design plan until it converges (no substantive issues remain)
argument-hint: "<path to plan file>"
allowed-tools: Read, Write, Bash(git *), Bash(echo *), Bash(dirname *), Bash(mktemp *), Bash(wc *), Task
---

# Design Review Loop — Review → Fix → Repeat Until Clean

Iteratively harden the design plan at `$ARGUMENTS`. Each round, a **fresh** reviewer
agent runs the `design-review` process against the plan's *current* state, then a fixer
agent applies the confirmed fixes. The loop ends when a round surfaces no substantive
issues, when the work stops converging, when the plan starts growing faster than it converges,
or when a round cap is hit. A final pass then clears whatever the loop left behind — the
trivial issues it deliberately skipped each round, plus any substantive issues still open — so
the plan is handed back with no known open issues except the questions and fixes that genuinely
need the user's decision.

**Model tiers.** This skill names models by role. `{{coding}}` is the tier for well-specified,
mechanical work — pass `model: "sonnet"`. `{{thinking}}` is the tier for judgment — pass
`model: "opus"`. To run on other models, remap those aliases with Claude Code's
`ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_OPUS_MODEL`, or swap the two quoted
values for another alias (`sonnet`, `opus`, `haiku`, `fable`) here.

This skill is **fully autonomous** once started — it does not prompt between rounds. It
commits the plan file after each fixer pass so every round is diffable and revertable.

## Why a loop with fresh agents

A single review only catches the issues visible in the plan's *original* state. Fixing
those issues changes the plan and can expose or introduce new problems. Re-reviewing
catches them — but only if the reviewer starts cold.

**The reviewer must begin from a blank context every round.** If it carried over the
previous round's findings, it would anchor on already-fixed issues and miss what the
edits newly exposed. Spawning a brand-new `Task` agent each round guarantees this: the
agent sees only the plan file as it stands now, with no memory of prior rounds. The
orchestrator (this skill) keeps the cross-round bookkeeping; the reviewer never sees it.

## Roles

- **Orchestrator** — this skill, running in the main context. Drives the loop, tracks
  per-round findings to detect non-convergence, commits after each fix, and writes the
  final summary. It does **not** review or edit the plan itself.
- **Reviewer agent** — a fresh `Task` agent (`subagent_type: "general-purpose"`) spawned each
  round. Runs `design-review` Phases 1–4 only and returns a structured issue list. By default uses
  whatever model the user currently has set — no override — since review quality should track the
  user's own model choice, not a fixed tier. A caller can explicitly request a different model for
  the reviewer (see Phase 0) — the same mechanism `branch-review-loop` offers — so a composite
  skill can get a stronger plan reviewer without restating this skill's process.
- **Fixer agent** — a `Task` agent (`subagent_type: "general-purpose"`, `model` = `{{coding}}`) spawned
  each round that has substantive issues, or new `needs user decision` questions to record (a
  question round, Phase 2). Edits the plan file to resolve them and reports what it
  changed. Fixing a confirmed, well-specified issue is comparatively mechanical, so `{{coding}}` is
  sufficient and keeps the loop cheaper.
- **Challenger agent** — autonomous mode only: a fresh `Task` agent (`subagent_type:
  "general-purpose"`, the reviewer model) spawned each round that has substantive issues, to
  challenge their severity before the loop acts on them (see `## Autonomous mode`).
- **Finalize agent** — a `Task` agent (`subagent_type: "general-purpose"`, `model` = `{{coding}}`)
  spawned at most once, after the loop ends, only if anything is left unresolved. Fixes the
  leftovers in one pass. Unlike the per-round fixer, its work is **not** re-reviewed — the point is
  to close out known issues, not to restart the loop.

## Process

### Phase 0: Preflight

1. Confirm `$ARGUMENTS` points to an existing plan file. If missing, ask the user for the path and stop.
2. Confirm the working tree is clean enough to commit the plan file per round
   (`git status --short -- <plan file>`). If the plan file already has uncommitted changes,
   commit them first so round commits are isolated. Run as two separate calls:
   `git add <plan file>`, then `git commit -m "design-review-loop: baseline"`. (A fixed string
   like this is safe inline; the meaningful per-round messages in Phase 4 are not — see there.)
3. Resolve the absolute path to the companion `design-review` skill. The reviewer runs as a
   subagent, which cannot use the Skill tool and does not share this skill's working directory,
   so it must be given an absolute filesystem path:
   !`echo "$(dirname "$CLAUDE_SKILL_DIR")/design-review/SKILL.md"`
   Use this absolute path wherever the reviewer prompt below says `<review skill path>`.
4. Generate a unique path for the round commit-message scratch file. The Write tool requires an
   absolute path, but a fixed name in the temp directory collides if the user runs this loop on another
   branch or worktree at the same time — so mint one per invocation:
   !`mktemp -u -t design-review-loop-commit-msg.XXXXXX`
   Use this exact path as `<commit msg path>` everywhere Phases 4 and 5 below reference it —
   each commit overwrites it, which is fine since commits are made one at a time.
5. Initialize round counter `N = 0`, an empty `history` of substantive issue summaries per
   round, and an empty `deferred` record of trivial issue summaries per round. Also record the
   plan's baseline line count (`wc -l <plan file>`) and start an empty record of per-round net
   line deltas. Also start an empty `recorded` list: the summary and section of each `needs user
   decision` question already written into the plan's `## Open Questions` by a fixer.

Set a round cap of **5** by default. If the user asked for a different cap, use that instead.

Set a growth budget of **10% of the baseline line count, or 25 lines, whichever is larger** by
default (see Phase 2's growth stop condition). If the user asked for a different budget, use that
instead.

Set no reviewer model override by default — the reviewer inherits the session's current model.
If the invocation explicitly requests a different model for the reviewer — a tier name (e.g.
"use the `{{thinking}}` tier for the reviewer") or an explicit alias — use it instead everywhere
Phase 1 spawns the reviewer agent. A tier name resolves through the declaration above.

Autonomous mode is off by default. If the invocation requests it (e.g. "autonomous mode"), the
overrides in `## Autonomous mode` below apply, including to the round cap and `deferred` set up here.

### Phase 1: Review (fresh agent)

Increment `N`. Spawn a **new** reviewer agent, using the reviewer model resolved in Phase 0 (no
override by default, so it inherits the user's current model; an explicitly requested override
otherwise). Its prompt must contain **only** the plan path and the instructions below —
never the findings or context from previous rounds.

> Run the `design-review` skill's process (Phases 1–4) on the plan file at `<plan path>`.
> Read the review process from the file at `<review skill path>` and follow it exactly for
> Phases 1–4: gather context, identify candidate issues, verify them in parallel with `Explore`
> agents, and confirm which are real.
>
> **Do not run that skill's Phase 5** — do not ask the user anything and do not edit the plan.
>
> Return confirmed issues only, as a list, exactly in the structured format that skill's Phase 4
> defines — `severity`, `summary`, `section`, `why`, `fix` for each, with severity classified by
> that phase's definitions. That includes findings whose fix is a **deletion** — report them like
> any other confirmed issue, naming exactly what to delete. Keep the `requires user judgment:`
> prefix on any fix its Phase 4 says to mark that way. Also return any open questions its Phase 4
> puts in the `needs user decision` category, labeled as such — they must be reported so the loop
> can surface them, but they are never fixed and never counted as a design flaw.
>
> Verification agents run in the background, so you will end your turn while they are pending; on those turns send only
> `WAITING: <n> verifier(s) pending`, never findings. Your final report — and only that — must begin with the exact first line
> `FINAL REPORT`, sent once, after every verification agent has returned.
>
> If there are no confirmed issues and no `needs user decision` questions, the report is `FINAL REPORT` followed by `NO ISSUES` on the next line.
> If verification ran without subagents, the line `Verification ran in-line: no subagents available.` follows `NO ISSUES` (or the issue list).

Act on the current reviewer's message whose first line is `FINAL REPORT` (markdown emphasis, heading markup, and
a trailing colon are tolerated) as soon as it arrives — do not wait for the reviewer's completion notification,
which may only be delivered much later and would stall the loop. Ignore every other message from the reviewer
(`WAITING:` notes, drafts, interim lists) — the reviewer sends them while its verifiers run and they may contain
unverified false positives. A `FINAL REPORT` arriving from an earlier round's reviewer is never mixed into the
current round; note it in the final summary instead. Collect the reviewer's structured result from that one
message. If the reviewer's completion notification arrives and it has sent no `FINAL REPORT`, re-spawn one
fresh reviewer for the same round (do not increment N); if that one also fails, stop the loop (**reviewer failure**): go to Phase 5 over the previous
completed round's trivial issues (if any, and its set-aside items not yet in `recorded` as Phase 5's record-only list), taken in full from its `FINAL REPORT` (`deferred` holds only
summaries), then Phase 6 — which still surfaces that round's
set-aside `needs user decision` questions and `requires user judgment` fixes, since they were never fixed. In round 1, say plainly that no review
completed; otherwise, say plainly that the last fix round went unreviewed.

### Phase 2: Decide whether to continue

Partition the confirmed issues into `substantive` and `trivial`. Set aside two kinds of item —
each is surfaced in the final summary, never fixed by this skill, never counted as
substantive. Questions are recorded in the plan's `## Open Questions` as they arise (Phase 3), the
remainder by the Phase 5 finalize pass:

- `needs user decision` open questions. One is *new* if it matches nothing in `recorded`
  (by summary/section, as `history` is matched).
- Confirmed issues whose `fix` carries the `requires user judgment:` prefix (`design-review`
  Phase 4). The finding is real, but its fix invents design surface — a new name, mechanism, or
  convention — that is the user's call, not an autonomous one.

Before applying the stop conditions, compare this round's issues against `deferred` (match by
summary/section, as for non-convergence). A re-report of a deferred trivial keeps its
**trivial** classification for the rest of this round, not just for the stop conditions below:
it is excluded from the substantive issues handed to this round's Phase 3 fixer, it is
re-appended to `deferred` with this round's other trivial issues, and — if this round turns out
to be the last one — it is counted among "its trivial issues" when Phase 5 gathers leftovers.
This holds regardless of the severity this round's fresh reviewer assigned — reclassification by
a reviewer who never saw the deferral is noise, not escalation.

Stop the loop and go to **Phase 5** if any of these hold:

- **Clean:** there are no confirmed issues (`NO ISSUES`).
- **Nothing fixable remains:** there are zero substantive issues (only trivial issues,
  `needs user decision` questions, and/or `requires user judgment` items), **unless** the round has
  new `needs user decision` questions — then it is a *question round*, below, and the loop does not
  stop. Trivial issues are not fixed *inside* the loop — fixing them round after round invites
  churn and they are not worth re-reviewing — they are cleared once at the end by the Phase 5
  finalize pass.
- **Round cap:** `N` has reached the cap (default 5).
- **Non-convergence:** the set of substantive issues this round is essentially the same as a
  previous round's (compare against `history` by summary/section). This means the fixer failed
  to resolve them or keeps reintroducing them — looping again will not help.
- **Oscillation / accretion:** substantive counts have failed to decline for **two consecutive
  rounds** (question rounds are left out; compare each round with the last round that had
  substantive issues) — whether or not the issues are net-new. One round of net-new follow-ons after a fix
  is normal; two is the signature of a loop manufacturing its own review surface, where each fix
  enlarges the plan and the enlargement is the next round's finding.
- **Growth:** at least two rounds have been committed, the plan grew in every one of them, and
  its net growth over the Phase 0 baseline exceeds the growth budget set there. A converging
  review shrinks or holds a plan as often as it grows one; monotonic growth means the loop is
  adding faster than it resolves.

Otherwise, record this round's substantive issue summaries in `history`, append this round's
trivial issue summaries to `deferred`, and continue to Phase 3.

**Question round.** When a round has zero substantive issues but new questions, run the Phase 3
fixer with the record-only list alone, commit as in Phase 4, and return to Phase 1. A question
round appends its trivials to `deferred` and adds nothing to `history`. The next reviewer sees the
recorded entries and either reports a resolved-question fix (a substantive round) or re-reports
them, now matching `recorded`, which ends the loop as *Nothing fixable*. The round cap and growth
stops apply unchanged; a question-only commit counts as a round and contributes its line delta. If
the fixer made no `## Open Questions` (record-only) edits — whatever trivials it fixed — the
questions were already in the plan and the `recorded` miss was fuzzy matching: stop as *Nothing
fixable* and go to Phase 5, since no question was recorded and another review would repeat this
one; commit first (Phase 4) only if the fixer made any edits at all, and otherwise make no
commit. With record-only edits, commit and return to Phase 1 as above.

### Phase 3: Fix (per-round agent)

Before spawning the fixer, print a summary of the substantive issues about to be fixed. Format it
as a short numbered list — one line per issue: `section: summary → fix`. Label it clearly, e.g.
`Round N — fixing X issue(s):` (a question round: `Round N — recording Y open question(s):`).
This gives the user visibility into what is being changed before
any edits happen.

Spawn a fixer agent with `model` = `{{coding}}`, passing: the plan path, the **substantive**
issues from this round (summary, section, why, fix for each), and the round's new `needs user
decision` questions as a **record-only** list (summary, section, why). Instruct it to:

> For each issue, edit the plan file at `<plan path>` to resolve it. Apply the suggested fix
> or a better one if the suggestion is wrong. Keep edits minimal and localized — change only
> what the issue requires; do not rewrite unrelated sections. Do not introduce new scope.
>
> When an issue's fix is a **deletion**, delete — do not soften it into a rewrite that keeps the
> text. Never add justification aimed at a future reviewer: if an issue's resolution is "the user
> decided X" or "risk Y is accepted", record it as a single line in the plan's `## Decisions`
> section (create the section if the plan lacks one), not as inline argument.
>
> Also follow the **record-only instructions** below for the record-only list.
>
> When done, return a one-line description of each edit you made and the section you touched.

Trivial issues from this round are **not** sent to the fixer — only the last round's trivial
issues matter, and they are handled once by the Phase 5 finalize pass.

**Record-only instructions** (shared by this phase's fixer and the Phase 5 finalize agent). Quote
this block in both prompts:

> For each **record-only** item, do not resolve it. Make sure the plan's `## Open Questions`
> section (create it at the end of the plan if it is missing) holds one entry for it. Phrase a
> `needs user decision` item as the question the user must answer, with one clause on why the code
> can't settle it. Phrase a `requires user judgment` item as the choice to make: whether to apply
> the proposed fix. If an existing entry already asks the same thing, leave it as it is rather
> than adding a duplicate. If the item came from an inline `TBD`/`TODO` marker, keep the marker
> and point it at the new entry. Skip any record-only item the current plan no longer raises.
> Drop or rewrite an existing `## Open Questions` entry that your edits made moot.

After the fixer returns (in any round, including a question round and one that hits the no-edit
stop), add to `recorded` the questions it actually wrote or found already present, and drop from
`recorded` any question whose entry it reports removing, resolving, skipping as no longer raised,
or dropping as moot. `requires user judgment:` fixes are not
recorded per round — they are choices about applying a fix, not questions the code can answer —
so they stay with Phase 5.

### Phase 4: Commit and loop

After the fixer returns, commit the plan file with a **meaningful message** that describes what was
actually fixed — not a generic round label. If the fixer made no edits (possible only in a question
round), make no commit. A question round whose fixer made no record-only edits then stops as
*Nothing fixable* and goes to Phase 5 (see Phase 2) instead of returning to Phase 1. Build the
message from the fixer's reported edits:

1. Compose the commit message:
   - **Subject** (≤ 72 chars): a concise summary of the round's plan fixes, e.g.
     `Clarify migration ordering; resolve ambiguous rollback step`. If the round had many fixes,
     summarize the theme rather than cramming each into the subject.
   - **Body**: one bullet per edit the fixer reported (its one-line descriptions), so the diff is
     self-documenting.
   - **No AI attribution** — no `Co-Authored-By` lines and no agent credit, in this and every
     other commit the loop makes (including the Phase 0 baseline).
2. Write that message to `<commit msg path>` (from Phase 0) using the **Write** tool. Do **not**
   pass the message inline with `git commit -m`: a meaningful message contains quotes, backticks,
   and other shell metacharacters that the command-safety checker flags, which would stall this
   autonomous loop on a permission prompt. Writing to a file and committing with `-F` keeps the
   bash command free of any message text.
3. Stage the plan file only — do not stage unrelated changes: `git add <plan file>`.
4. Commit: `git commit -F <commit msg path>`.
5. Record the new commit's short SHA and subject for the final summary, plus the round's net line
   delta for the plan file (from the commit's diffstat), then return to **Phase 1** with a fresh
   reviewer agent.

Run `git add` and `git commit` as **separate** Bash calls — never chained with `&&`. Each is then a
plain `git …` invocation that matches the `Bash(git *)` allowlist and clears the checker without a
prompt.

### Phase 5: Finalize — fix whatever the loop left behind

Gather everything the loop did not resolve, from the **last completed** review round only (earlier
rounds' issues were either fixed or re-reported by the next reviewer; on a reviewer-failure stop that
is the round before the failed one; its substantive issues were fixed, so only its trivial issues go to
the finalize agent, along with its set-aside items to record (below); those trivial issues predate that round's fix commit, so tell the finalize agent to re-locate
each in the current file and skip any that no longer apply):

- Its trivial issues — never fixed inside the loop, by design.
- If the loop stopped on round cap, non-convergence, oscillation/accretion, or growth: its
  unresolved substantive issues too — the newest crop of real findings, not the least
  consequential leftovers.

`needs user decision` questions and `requires user judgment` issues are **never** sent to the
finalize agent as issues to fix. They are sent as a separate **record-only** list: the last
completed round's `requires user judgment` items, plus its `needs user decision` questions not in
`recorded`. The reviewer raises many of them from outside `## Open Questions` (an inline `TBD`, an
under-specified section, a fix that would invent design surface), and without this step they would
exist only in the Phase 6 summary.

If there is nothing left (the loop stopped clean, or every set-aside question is already in
`recorded` and nothing else is left — as after a question round), skip this phase entirely:
there is nothing to finalize or commit.

Otherwise, print the items about to be handled, one line each: `section: summary`. Label them e.g.
`Finalizing X leftover issue(s), recording Y open question(s):`. Then spawn one finalize agent with
`model` = `{{coding}}`, passing the plan path, the list of issues to fix (summary, section, why, fix
for each) and the record-only list (summary, section, why, plus the proposed fix for a
`requires user judgment` item). Instruct it to:

> For each issue, edit the plan file at `<plan path>` to resolve it. Apply the suggested fix or a
> better one if the suggestion is wrong. Keep edits minimal and localized — change only what the
> issue requires; do not rewrite unrelated sections and do not introduce new scope. When an
> issue's fix is a **deletion**, delete rather than rewriting around the text, and never add
> justification aimed at a future reviewer — a resolution of the form "the user decided X" or
> "risk Y is accepted" belongs as one line in the plan's `## Decisions` section. If any issue
> cannot be resolved without a decision you are not in a position to make, leave it alone and say
> so rather than guessing.
>
> Follow the record-only instructions from Phase 3 for the record-only list.
>
> When done, return a one-line description of each edit you made and the section you touched,
> plus anything you deliberately left unfixed and why.

When it returns, commit the plan file using the **same commit protocol as Phase 4** (compose a
meaningful message, write it to `<commit msg path>` with the Write tool, `git add <plan file>`,
`git commit -F <commit msg path>`, each git call separate, no AI attribution). If the agent made
no edits, make no commit.

Do **not** re-review after this pass and do **not** re-enter the loop — this is a single closing
pass. Anything the finalize agent reports as deliberately left unfixed goes into the Phase 6
summary rather than being silently dropped.

### Phase 6: Final summary

When the loop and the finalize pass are done, output a concise report:

- **Outcome** — which stopping condition ended the loop (clean / nothing fixable / round cap /
  non-convergence / oscillation-accretion / growth / reviewer failure).
  On reviewer failure, also state whether no review completed (round 1) or the last fix round
  went unreviewed, and list any stray earlier-round `FINAL REPORT` that was set aside.
- **Rounds run** — `N`, with a one-line note per round on what was found and fixed. If any round's
  `FINAL REPORT` ended with `Verification ran in-line: no subagents available.`, say so.
- **Plan size** — the baseline line count, each round's net delta, and the final count. Always
  report it, not only on a growth stop: it is the one signal that shows whether the loop
  hardened the plan or just inflated it.
- **Finalize pass** — what it cleared, or that there was nothing left to finalize. If it was
  handed unresolved *substantive* issues (an accretion, growth, cap, or non-convergence stop),
  say so plainly — those were real findings closed by an unreviewed pass.
- **Remaining issues** — anything the finalize agent left unfixed, so the user can decide what to
  do next.
- **Fixes left for the user** — confirmed issues whose fix was marked `requires user judgment`.
  List each with its section and suggested fix: they are real findings the loop deliberately did
  not apply because the fix would invent design surface the user should choose.
- **Open questions left for the user**: the `needs user decision` questions still open at the end (the last completed round's
  set-aside questions; an entry leaves `recorded` when a round resolves it). They are recorded in `## Open Questions`
  as they arose, the remainder by Phase 5. Call these out explicitly rather
  than burying them among the rest — they are the one thing this skill deliberately does not
  resolve, in the loop or in the finalize pass.
- **Commits** — the per-round fix commits and the finalize commit (short SHA + subject line), so
  the user can review or revert the diff.

Do not prompt the user during the loop. If the loop stopped on non-convergence or the round cap
with substantive issues outstanding, say so plainly — the finalize pass takes one shot at them, and
whatever survives is reported, not looped on again.

## Autonomous mode

Off by default. When the invocation requests it (e.g. "autonomous mode"), these overrides apply
phase by phase; everything not listed here is unchanged. Its purpose is to keep looping as long as
reviewers raise substantive issues, to make each of those issues survive a severity challenge
first, and to fix trivial issues in the round they appear.

1. **No round cap.** Phase 0 sets no cap. A caller-specified cap is ignored in this mode.
2. **Stop conditions (Phase 2).** Drop *round cap*, *oscillation / accretion*, and *growth*: all stop the loop
   while substantive issues are still being raised, which is exactly what this mode is for. Keep:
   - *Clean* and *nothing fixable remains*. The loop runs only while substantive issues
     exist, and trivials never extend it. The one exception is Phase 2's question round: new
     `needs user decision` questions get one more round, as in default mode.
   - *Non-convergence*. A substantive set that matches an earlier round's means the next round will
     repeat this one. Without a cap, this and *escalation* are the guards against a loop
     that cannot make progress.
   - *Escalation*. A substantive finding matches a `trivial_ledger` entry (same section and subject,
     as in item 5): a late round is raising as significant something an earlier round settled as a
     nit. That is the signature of a loop churning on its own edits rather than converging.
   - *Reviewer failure*, unchanged.
3. **Trivial ledger replaces `deferred`.** Phase 0 initializes an empty `trivial_ledger` instead of
   `deferred`. Each entry holds the issue's summary, its section, and the fixer's one-line report on
   it, including a report that the fixer declined the fix.
4. **Severity challenge (Phase 2, right after the set-aside).** With nobody watching to push back on an inflated
   severity and no round cap, every overrated finding buys a fix round and a review of the edits it
   caused. So when a round has substantive issues, spawn a fresh challenger agent
   (`subagent_type: "general-purpose"`, the reviewer model resolved in Phase 0) once Phase 2 has set
   aside `needs user decision` and `requires user judgment` items, which are never sent. Its prompt
   holds only the plan path, `<review skill path>`, and this round's remaining substantive issues,
   numbered and in full — never the round's trivials, the ledger, or anything from earlier rounds. Instruct it:

   > Each issue below was classified **substantive** by a reviewer. Challenge that severity, not the
   > issue's existence, which has been verified. Read the severity definitions in Phase 4 of the
   > file at `<review skill path>`, then read the plan and the code each issue's `why` cites.
   > Start from the position that each issue is trivial. An issue stays substantive only if it meets
   > that Phase 4's substantive bar: you can state the concrete failure yourself, not just repeat
   > the reviewer's `why`.
   > Always keep two kinds, which that Phase 4 makes substantive by definition: a resolved open
   > question, and verified excess whose fix deletes a work item or a section-scale block.
   > You may downgrade, never upgrade or drop. Do not edit anything and do not spawn agents.
   >
   > Your report must begin with the exact first line `CHALLENGE REPORT`, followed by one line per
   > issue: `<n> KEEP — <the concrete failure>` or `<n> DOWNGRADE — <why it misses the bar>`.

   Act on its message whose first line is `CHALLENGE REPORT`, with the same tolerance and timing as
   the reviewer's `FINAL REPORT` (Phase 1). A downgraded issue is a trivial for the rest of the
   round: the ledger filter, the in-round fix, the ledger, and Phase 5 all treat it as one, and the
   orchestrator keeps the challenger's reason for the summary. An issue marked `KEEP` or missing
   from the report stays substantive. If the challenger completes without a `CHALLENGE REPORT`,
   keep the reviewer's severities for this round, note it in the summary, and do not re-spawn; a
   failed challenge must not stall or stop the loop. Everything after this step, including
   `history` and the non-convergence comparison, sees the post-challenge classification, so
   *escalation* fires only on a finding that survived the challenge. A downgraded re-raise of a
   ledgered trivial is simply dropped by the ledger filter.
5. **Ledger filter (Phase 2, after the challenge, before the stop conditions).** Drop any
   trivial from this round that matches a ledger entry. A match has the same section **and** the same subject (the same
   identifier, phrase, or construct), whether the new finding asks to repeat, refine, or reverse
   the earlier edit.
   - When unsure, drop it. A skipped nit costs nothing; a flip-flop costs a commit and a review
     round.
   - A ledgered item re-reported as substantive is dropped from this round's issues and triggers
     the *escalation* stop (item 2). Keep its summary, section, and matched ledger entry for the final
     summary.
   - Count the dropped items per round for the summary.
   - A round left with no issues after the filter and no set-aside items stops as *Clean* and skips Phase 5, even though the reviewer did not literally return `NO ISSUES`.
   - A substantive finding on a different subject is never dropped just because it shares a
     ledgered section.
6. **Fix trivials in-round (Phase 3).** When a round has substantive issues, the fixer receives
   them **plus** the round's surviving trivials, in the same prompt. Phase 3's pre-fix printed list
   includes the trivials being sent, and the fixer returns one line per issue it was given,
   including any it declined. After the fixer returns, the orchestrator appends every trivial it
   sent to `trivial_ledger`, with the fixer's line. Trivials alone never trigger a fix round;
   that is the *nothing fixable* stop. A question round (Phase 2) also sends its fixer the round's
   surviving trivials, since a fixer is running anyway, and appends them to the ledger; its no-edit
   stop is scoped the same way (no record-only edits, whatever trivials it fixed). No severity
   challenge runs on a question round, since it has no substantive issues.
7. **Finalize (Phase 5).** Same shape as today. In every case, it also gets Phase 5's record-only list
   (the last completed round's set-aside items not yet in `recorded`). The issues it fixes depend on why the loop stopped:
   - *Nothing fixable*: the last round's surviving (post-filter) trivials — none after a no-edit
     question-round stop, whose fixer already fixed or declined them and ledgered them (as in the
     reviewer-failure bullet).
   - *Non-convergence*: those trivials plus the unresolved substantive issues.
   - *Escalation*: the surviving trivials plus the round's other unresolved substantive issues.
     The escalated items are not sent: their ledger entry records a deliberate in-round fix or
     decline, so overturning it is the user's call, and Phase 6 lists them instead.
   - *Reviewer failure*: none. This overrides Phase 1's reviewer-failure routing, which
     sends the previous round's trivials to Phase 5; in this mode they are already in
     `trivial_ledger`, fixed or declined in-round. If that round set nothing aside either, skip
     Phase 5.

   Trivials the finalize agent fixes are not added to the ledger, since nothing reviews after it.
8. **Final summary (Phase 6).** The outcome list drops round cap, oscillation-accretion, and
   growth, and adds escalation. Each round's note adds how many substantive issues the challenge downgraded,
   how many trivials were fixed, and how many ledgered trivials were skipped. It lists each
   downgraded issue by summary and section with the challenger's reason, and notes any round whose
   challenge failed. It also lists each escalated item, by summary and section, with the ledger entry it matched, as
   left for the user.

`needs user decision` questions and `requires user judgment:` fixes are set aside before the
trivial partition, exactly as in default mode. A trivial that carries that prefix is never sent to
the fixer, in either mode.

## Notes

- Keep the reviewer's prompt free of prior-round context. This is the one invariant that makes the
  loop work; if you ever find yourself summarizing earlier findings into the reviewer prompt, stop.
- The orchestrator never edits the plan or runs the review itself — delegating both keeps its own
  context from accumulating round-over-round bias and keeps roles auditable via the per-round commits.
- The Phase 5 finalize pass is deliberately unreviewed. Re-reviewing it would restart the loop
  over changes that are usually the least consequential ones left — trivials the loop skipped. On
  a cap, non-convergence, accretion, or growth stop that is *not* true: the pass gets the last
  round's unresolved substantive issues, which is why Phase 6 must name them explicitly rather
  than filing them under routine cleanup. Either way it runs, and whatever it introduces is the
  accepted cost of never handing back a plan with known open issues — callers get that guarantee
  from this skill and should not re-implement it.
- This skill builds directly on `design-review`; if that skill's process changes, this loop inherits
  the change because the reviewer agent is told to follow the `design-review` SKILL.md at its
  resolved absolute path (`<review skill path>`). The issue fields, severity definitions, and the
  `needs user decision` category come from `design-review` Phase 4's output contract, not from
  this skill.
- `design-review-loop` and `branch-review-loop` are deliberate near-mirrors. When changing shared
  loop mechanics here (preflight, stop conditions, commit protocol, reviewer/fixer roles, model
  overrides), make the same change in the sibling skill — history shows they drift otherwise.
- Three mechanics here are **deliberately not mirrored** in `branch-review-loop`: the growth stop
  condition (interactive mode only; autonomous mode has none) and the plan-size bookkeeping it needs,
  and per-round recording of `needs user decision` questions with the question round (code has no
  `## Open Questions` for a later reviewer to resolve). A plan's own bookkeeping (Files to Modify,
  step lists, rationale) turns every addition into a fresh consistency obligation a later
  reviewer will find violated, so an unbounded plan review accretes; diff size is not the
  analogous signal for code, where fixes are checked by tests rather than by whether five other
  sections re-enumerate them. The tightened oscillation/accretion rule *is* mirrored.
- Autonomous mode (`## Autonomous mode`) is a shared loop mechanic: it must stay mirrored in
  `branch-review-loop`, which differs only in using location for section, taking the challenge's bar from `branch-review`'s Phase 4 (a runtime failure), and lacking the question-round carve-outs in items 2 and 6. Never let the
  challenge downgrade a resolved open question or deletion-scale excess — that would undo the
  symmetric-review rule. The `autonomous-design-review-loop` skill is a thin wrapper that enables it.
