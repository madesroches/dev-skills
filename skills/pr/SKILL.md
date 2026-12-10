---
name: pr
description: Run lints/tests, finalize plan file, and create a pull request
argument-hint: "[AFK mode]"
allowed-tools: Bash(git *), Bash(gh *), Bash(mv *), Bash(mkdir *), Bash(ls *), Bash(mktemp *), Read, Glob, Grep, Edit, Write, Task, AskUserQuestion
---

# Pull Request — Lint, Test, and Submit

Create a pull request for the current branch after running lints/tests and finalizing any associated plan file.

**Model tiers.** This skill names models by role. `{{coding}}` is the tier for well-specified,
mechanical work — pass `model: "sonnet"`. `{{thinking}}` is the tier for judgment — pass
`model: "opus"`. To run on other models, remap those aliases with Claude Code's
`ANTHROPIC_DEFAULT_SONNET_MODEL` / `ANTHROPIC_DEFAULT_OPUS_MODEL`, or swap the two quoted
values for another alias (`sonnet`, `opus`, `haiku`, `fable`) here.

## AFK mode

Off by default. When `$ARGUMENTS` requests it (`AFK mode`), never prompt the user: each place
below that would ask takes the default in this table instead, and every default taken is listed in
the final output under `Decisions taken (AFK mode):`. A caller may append a list of decisions it
already took (`ship-issue`'s AFK mode does); keep it for the PR body's `## Decisions taken` section.

| Prompt | AFK-mode default |
|---|---|
| No issue found (Phase 1) | Open the PR without an issue link. |
| No checks documented for a changed area (Phase 2) | Run no checks for that area. Say so in the PR body's `## Test plan`. |
| Plan has incomplete steps (Phase 3) | Leave the plan in `tasks/` and list the incomplete steps in the PR body's `## Summary`. |
| Auto-fixable lint failure (Guidelines) | Apply the auto-fix, commit it, and re-run the failing checks once. If they still fail, stop as usual. |

Failing checks, a diverged remote, and every other existing stop still stop. Stopping is not
blocking: the skill ends and reports.

## Process

### Phase 1: Gather Context

1. `git branch --show-current` — identify the current branch
2. Resolve the base branch: `git symbolic-ref --short refs/remotes/origin/HEAD`, stripping the
   `origin/` prefix; if that fails (no remote HEAD configured), fall back to `main`. Use this as
   `<base>` everywhere below.
3. `git log --oneline <base>..HEAD` — list commits in this branch
4. `git diff <base>...HEAD --stat` — file summary to determine which areas changed (three-dot:
   diffs from the merge-base, so commits that landed on `<base>` after the branch point don't
   show up as spurious changes)
5. Identify the originating GitHub issue:
   - First, check the plan file found in `tasks/` (see Phase 3) — plans typically have `**GitHub Issue**: #123` or a URL on line 3
   - If no plan file, check commit messages and branch name for issue references (e.g., `#123`, `issue-123`)
   - If not found there, search GitHub issues: `gh issue list --search "<branch name or feature keywords>" --state open` and `--state closed`
   - If still no match, ask the user with AskUserQuestion (AFK mode: see the table above)

### Phase 2: Run Lints and Tests

Discover and run the project's lint, format, and test commands:

1. Read the project's `CLAUDE.md` (and `AI_GUIDELINES.md` if present) to find documented lint, format, and test commands
2. From `git diff <base>...HEAD --stat`, determine which areas of the codebase changed
3. Match changed areas to the relevant commands discovered in step 1. For example, if `CLAUDE.md` documents separate commands for `rust/`, `python/`, and `frontend/` directories, only run the checks for directories with changes
4. Launch independent checks in parallel using the Task tool. For each check, the task prompt should include the exact command to run and the working directory
5. If no `CLAUDE.md` exists or no commands are documented for a changed area, ask the user with AskUserQuestion what checks to run (AFK mode: see the table above)

If any check fails, report the failures and stop. Do NOT create the PR. Tell the user what needs to be fixed.

### Phase 3: Plan File Management

The plan file should already be part of the branch's diff (moved/updated and committed). Verify this:

1. Check `git diff <base>...HEAD --stat` for plan file changes in `tasks/`
2. If a plan file was moved to `tasks/completed/`, good — note it for the PR description
3. If a plan file exists in `tasks/` (not `completed/`) and relates to this branch:
   - Read it and check if all implementation steps are completed based on the commits; a step that a `## Decisions` entry records as dropped or changed counts as complete
   - If incomplete, ask the user: "The plan still has incomplete steps. Should I update it and commit before creating the PR?" (AFK mode: see the table above)
   - If done, move it to `tasks/completed/`, commit the move, then proceed
4. If the plan has an associated mockups folder (`tasks/<slug>_mockups/`, referenced from the plan's `## Mockups` section) and it still exists at that path, move it to `tasks/completed/<slug>_mockups/` in the same commit as the plan move
5. If no plan file is found, that's fine — proceed without one

### Phase 4: Update Changelog

Update `CHANGELOG.md` with the changes from this branch.

1. Read `CHANGELOG.md` to understand the current format and the unreleased section (`## Unreleased`
   or `## [Unreleased]`). Also read any changelog convention the project documents, usually in
   `CONTRIBUTING.md`, `CLAUDE.md` or `AGENTS.md`. A documented convention overrides the defaults
   below.
2. Review the commits (`git log --oneline <base>..HEAD`) and the PR summary you're about to write
3. Add concise bullet points under the unreleased section:
   - Group under an existing category header (e.g., `### Added` / `### Fixed`, or bold
     `**Enhancements:**` / `**Bug Fixes:**`) or create a new one if nothing fits
   - **Subject sections.** If the categories are split further into subject sections (e.g.,
     `#### Guardian` under `### Added`), pick the subject from the issue's or PR's `area:` label
     (`gh issue view <n> --json labels`), else from the area of the codebase the diff touches. With
     several labels, take the one a reader would look under first. If the subject section does not
     exist yet, create it where the existing order puts it (usually alphabetical)
   - **Position.** In a subject section, add the entry at the **end** of the section, never at the
     top: the grouping exists so that branches on different subjects edit different lines and
     rebase without conflicts, and branches on the same subject still conflict if they all insert
     at the top. Without subject sections, follow where existing entries are added
   - Each bullet should be a short description with the issue number in parentheses, e.g., `* Add zoom buttons to chart (#123)`
   - Match the style of existing entries (bullet character, wording, line wrapping, where the
     issue/PR number goes)
   - Don't duplicate entries that are already in the changelog
4. Stage and commit the changelog update as two separate calls: `git add CHANGELOG.md`, then
   `git commit -m "Update changelog"`
5. If no `CHANGELOG.md` exists, skip this phase

### Phase 5: Create the Pull Request

1. Rebase onto the latest base, then make sure the remote has the branch's commits:
   - `git fetch origin <base>`
   - `git rev-parse --abbrev-ref --symbolic-full-name @{u}` to check whether an upstream is set
   - **No upstream** (the branch was never pushed, so rewriting its commits is safe): if
     `git merge-base --is-ancestor origin/<base> HEAD` fails, the branch is behind — run
     `git rebase origin/<base>`. On conflicts, spawn a fresh `Task` agent (`general-purpose`,
     `model` = `{{coding}}`) with the conflicting files and the instruction to read both sides (and
     `git show REBASE_HEAD`), edit the files to keep the intent of **both** changes with no conflict
     markers left, never run `git add`/`git commit`/`git rebase`, and say so instead of guessing if
     the sides genuinely contradict. Then check `git diff --check`, stage the resolved files by
     explicit path and run `GIT_EDITOR=true git rebase --continue`; a later conflicting commit gets
     a fresh resolver. If a resolver reports ambiguity, leaves markers, or the rebase stops more
     than 5 times, run `git rebase --abort` and **stop and report** the conflicting files. Keep a
     list of each resolved file and how it was resolved, and include it in the final output (and
     the PR body's `## Summary` as a "Resolved rebase conflicts" bullet) — resolutions are never
     silent. If the rebase applied, re-run the
     Phase 2 checks for the changed areas (the base moved under the branch) and stop on a
     failure as usual. Then push with `git push -u origin <branch>`.
   - **Upstream set**: compare with `git rev-list --left-right --count @{u}...HEAD`. If the remote
     has commits the local branch lacks (left count > 0), **stop and report** — never force-push
     over them, and never pull automatically; let the user reconcile and re-run. Otherwise, if
     `git merge-base --is-ancestor origin/<base> HEAD` fails (the branch is behind the base), record
     the remote tip (`git rev-parse @{u}`) and rebase exactly as in the no-upstream case (resolver
     included), then push with `git push --force-with-lease=<branch>:<recorded tip>` — the lease
     refuses if someone pushed meanwhile (then stop and report). If the branch is current with the
     base: push with `git push` when strictly ahead, nothing when level.

2. Build the PR description:
   - Title: concise summary of the changes (under 70 characters)
   - Body must include:
     - `## Summary` — bullet points describing what changed and why
     - `Closes #<issue>` or `Fixes #<issue>` to link the originating issue (use `Closes` for features, `Fixes` for bugs)
     - `## Test plan` — how to verify the changes work. If the plan file has a
       `## Manual Verification` section, copy its steps in verbatim (commands and expected
       results) alongside the automated coverage, so a reviewer can re-run the manual checks
       straight from the PR body
     - If a plan file was moved to completed, mention it: "Design plan: `tasks/completed/<file>`"
     - AFK mode: `## Decisions taken` — the caller's list first, then one line per default taken
       from the table above. Omit the section if both are empty.

3. Create the PR. Write the body to a scratch file first — do **not** pass it inline (via
   `--body` or a heredoc): PR bodies contain backticks, quotes, and other shell metacharacters
   that the command-safety checker flags, which stalls on a permission prompt. Mint a unique
   path for the body file:
   !`mktemp -u /tmp/pr-body.XXXXXX`
   Write the body to that exact path with the **Write** tool, then:
```
gh pr create --title "<title>" --body-file <body file path>
```

4. Output the PR URL when done. In AFK mode, follow it with `Decisions taken (AFK mode):`, one
   line per default taken from the table above (or `none`).

## Guidelines

- Never amend commits or plain force-push during this process. The one history rewrite allowed is the
  Phase 5 rebase onto `origin/<base>`, pushed (if the branch already had an upstream) only with
  `--force-with-lease` against the recorded remote tip
- Never add AI attribution: no `Co-Authored-By` lines in commits and no "Generated with Claude
  Code" (or similar) footers in the PR body — commits and the PR must read as authored by the
  repository's normal author
- If lints fail with auto-fixable issues (e.g., formatting), ask the user if they want you to fix and commit before retrying (AFK mode: see the table above)
- The issue link is important — always try to find it before falling back to asking
- Keep the PR title short and descriptive — put details in the body
- Match the existing PR style in the repository
