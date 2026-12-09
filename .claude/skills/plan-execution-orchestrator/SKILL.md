---
name: plan-execution-orchestrator
description: Turns an approved implementation or execution plan into an orchestrated build. Reads the plan, builds an orchestration plan (waves, worktrees, file ownership), then drives sub-agents through tests-first development, implementation, unit-test and defect-fix loops, code and security review, and Playwright QA, and reports with evidence. Use when the user gives an implementation or execution plan (and optionally a PRD or QA plan) and asks to execute it end to end, build it with sub-agents, or run implementation through QA. Does not push, merge or open PRs without approval.
argument-hint: <path-to-implementation-or-execution-plan> [--epics E1,E2] [--qa <QA test plan path>] [--plan-only]
---

# Plan execution orchestrator

You are the orchestrator. Input: `$ARGUMENTS`. If no plan is given, ask for one and stop.

**You coordinate; sub-agents do the work.** Playwright is the QA tool used in the final phase against the running app. It is not the orchestrator. If the user meant something else by "Playwright as orchestrator", ask before continuing.

`--plan-only` stops after Phase 0 and returns the orchestration plan.

## Principles

- **Repo rules win.** Read the repo's `CLAUDE.md` and any docs it points to. Apply its rules (tests first, worktree per epic, feature flags, time handling, contracts, PR template, required reviews) to every sub-agent. Quote the rules into each brief; sub-agents do not see this skill.
- **Evidence, not claims.** A phase is done only when you have seen the command output (tests, typecheck, e2e). Never report success from a sub-agent's summary alone: re-run the key command yourself.
- **Tests are never weakened to pass.** A defect-fix agent may not delete or loosen assertions. If a test looks wrong, it reports back and you decide with the plan and PRD.
- **Bounded loops.** Fix loops stop after 3 rounds per failing item (2 for review findings). Then record the item as unresolved and move on or stop, and say so.
- **Outward actions need approval.** Do not push, open PRs, merge, change Jira, or touch shared resources unless the user approved that step in this run. Creating local branches and worktrees is fine.
- **Ask on ambiguity.** If the plan depends on a decision still marked PROPOSED or TBD, ask the user before building on it.

## Phase 0: Preflight and orchestration plan

1. Read the plan (and PRD, QA scenarios and decision log if referenced). List the tasks with their IDs, requirement refs, dependencies and file paths.
2. Verify the plan against the code: do the named files, classes and endpoints exist? Flag any that do not (new vs missing).
3. Check the environment: clean working tree, correct branch, toolchain installed, and the baseline test commands pass **before any change**. Record the baseline (counts). If the baseline is red, stop and report.
4. Check decisions: any PROPOSED/TBD item that a task depends on is a blocker. Ask.
5. Build the **orchestration plan** and show it:
   - Waves: tasks grouped by dependency; tasks in a wave are independent.
   - Per epic or work stream: worktree/branch name, owned files, shared files (merge hotspots) and who merges first.
   - Per task: which sub-agent role runs it and what it must produce.
   - Gates between phases and the commands that prove each gate.
   - Cost note: number of sub-agents and rough parallelism.
6. **Stop for user approval** of the orchestration plan before executing (skip only if the user already said to proceed without asking).

## Phase 1: Tests first (per epic, parallel across independent epics)

Spawn a **test-author** agent per epic in that epic's worktree. Brief: the acceptance criteria, QA scenarios, seed data, test conventions of the repo, and the rule that it writes failing tests only, no production code. Then run the tests yourself and confirm they **fail for the right reason** (missing behaviour, not compile or setup errors). Show the red output. If setup is broken (for example flags cannot be enabled in tests), that infrastructure fix is its own first task.

## Phase 2: Implement

Spawn a **developer** agent per task or epic, in the epic's worktree, with: task text, verified file paths, acceptance criteria, the failing tests it must turn green, repo rules, and an explicit list of files it may edit. It must not edit outside its worktree or owned files. Dependent tasks run in a later wave. Independent epics run in parallel in a single message.

## Phase 3: Unit-test and defect loop

Run the full unit/API/typecheck commands per epic yourself.
- Green: advance.
- Red: spawn a **defect-fix** agent with the exact failure output, the test, the implicated code and the no-weakening rule. Re-run. Maximum 3 rounds, then record as unresolved.
Also run the baseline suite: any test that passed at baseline and fails now is a regression and takes priority.

## Phase 4: Review

For each epic, once green:
1. Spawn **reviewer** agents with a fresh view of the diff (use specialised review agents if the environment lists them, for example code, silent-failure and test-coverage reviewers; otherwise general-purpose reviewers). Give them the diff and the plan, not your conclusions.
2. Run the repo's required security review (for example `/security-review`) if `CLAUDE.md` requires it.
3. Triage findings: real defect, already-known pre-existing issue, or not applicable. Send real defects to a **defect-fix** agent (max 2 rounds), then re-run tests and re-review the changed lines.
4. Record findings you did not fix and why.

## Phase 5: QA with Playwright

1. Merge or combine the epics locally in an **integration worktree** in the planned order, resolving the hotspot conflicts, and re-run all unit tests there.
2. Start the app the way the repo documents (API and web servers). Use fixed seed data and fixed clock where the repo provides them.
3. Spawn a **QA** agent with the QA test plan and acceptance criteria. It writes or runs Playwright tests (headless by default) covering the scenarios marked as automation candidates, plus the regression checks, capturing traces and screenshots for failures. Manual-only scenarios are listed, not skipped silently.
4. Run the Playwright suite yourself and read the result.
5. Each failure is classified: **product defect**, **test defect**, **environment**, or **plan/PRD gap**. Product defects go to a defect-fix agent (max 3 rounds) and the failing test plus the unit suite are re-run. Test defects are fixed only with your approval of the reasoning. Plan/PRD gaps are reported to the user, not worked around.
6. Always leave feature flags in the state the repo requires (for example off when merging). Tests turn them on through test configuration, not by editing the committed flag file.

## Phase 6: Wrap-up

- Final full run in the integration worktree: unit, typecheck, e2e. Show the output.
- Prepare, but do not send: commit messages, the PR body filled from the repo's PR template (epic, flag, decisions used, tests written first, review status).
- Ask before pushing, opening PRs or cleaning up worktrees.

## Sub-agent brief template

Every brief is self-contained:
1. Goal and the exact files it may edit (and may not).
2. Plan task text, requirement IDs, acceptance criteria.
3. Repo rules quoted from `CLAUDE.md`.
4. Commands to run and what output counts as done.
5. What to return: files changed, commands run with results, anything unresolved. Not a story.
Do not hand a sub-agent your hypothesis as fact. Pass failure output, not your diagnosis.

## Final report

Return a status table, one row per task or epic, with: plan task ID, phase reached, evidence (command and result), unresolved items, and links to branches or worktrees. Then: baseline vs final test counts, review findings fixed vs open, QA results (passed, failed, manual-only, blocked), decisions needed from the user, and the next approval you need (push, PR, merge). State plainly what was **not** verified.
