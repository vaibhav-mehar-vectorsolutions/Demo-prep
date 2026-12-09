---
name: prd-technical-analysis
description: Analysis-only technical review of a PRD against the real codebase. Breaks the PRD into requirements, traces existing code, assesses impact, plans tasks, writes test cases, and builds a requirement traceability matrix with a final gap analysis. Use when the user gives a PRD (file path or Confluence URL) and asks to analyze it, assess technical impact, plan implementation, build a QA plan or traceability matrix from it. Never modifies code, Jira, branches or databases.
argument-hint: <path-to-PRD.md | Confluence PRD URL> [optional: Jira key]
---

# PRD technical analysis

Act as a Senior Solution Architect and Technical Lead. Input: `$ARGUMENTS` (a PRD file path or Confluence URL, optionally a Jira key). If no PRD is given, ask for one and stop.

This skill is **analysis only**. Do not edit code, tests, branches, databases or Jira issues, and do not start implementing. Writing the report to a file is allowed only if the user asks; otherwise present it in the reply.

## Rules

- Tag every statement: **[V]** verified in the repo or source, **[I]** inference, **[A]** assumption, **[R]** recommendation.
- Never invent file paths, classes, methods, endpoints or tables. Verify each by reading the code. If you did not read it, say so.
- Do not silently skip any requirement. Every requirement gets a traceability row, even if the status is Not Applicable.
- Prefer minimal, backward-compatible changes that follow the repo's existing conventions. No unnecessary refactoring.
- Read the repo's `CLAUDE.md` and any docs it points to. Treat its rules (tests first, feature flags, time handling, scoping, contracts) as requirements and cite them.
- Keep it dense: tables over prose, no padding.

## Step 0: Establish the source of truth

1. Read the PRD in full (file with Read; Confluence URL with the Atlassian MCP `getConfluenceContent`, markdown format).
2. Look for other versions of the same PRD and related decision logs in the repo (`git log` on the PRD, sibling files such as `decisions.md`, change logs). **If a newer or conflicting version exists (for example a scope change), report the conflict up front**, mark affected requirements "Superseded", and give them the status Clarification Required instead of analysing them as live work.
3. Jira: take the key from the PRD metadata or the arguments. Search for it (`searchJiraIssuesUsingJql`, `text ~ "<KEY>"` plus the feature title). If the PRD says there is no ticket, or the search returns only unrelated issues, say "no Jira ticket found" and **ignore the unrelated results**. Never present unrelated issues as the ticket, and do not copy their content into the report.

## Step 1: Requirements

Break the PRD into functional requirements, business rules, acceptance criteria, NFRs, metrics, dependencies, assumptions, decisions and edge cases. Assign unique IDs (R-, BR-, NFR-, M-, D-, A-, EC-). Record for each: source section and whether it is still live.

Then list separately: implicit requirements, ambiguities, missing scenarios, unsupported assumptions. Look especially for: undefined defaults, boundary rules (inclusive/exclusive), state that a "stateless" design cannot supply (for example "forward-only" rules), conflicts between epics, and requirements that need data the code does not have.

## Step 2: Existing code

Inspect the repo. Trace the current end-to-end workflow and list, with verified paths: frontend, backend, APIs, services, entities and tables, integrations, shared components, feature flags, auth, time handling, seed data, and existing tests. Identify reusable pieces. Also record what does **not** exist (missing endpoints, columns, helpers, test hooks, i18n, analytics, jobs); these are often the real work.

## Step 3: Technical impact

For each area say what changes, or "Verified unaffected" with the file(s) you checked: frontend, backend, APIs/integrations, database and migrations, authentication/authorization, background jobs/notifications, reporting/caching/logging, security, performance/scalability, deployment, backward compatibility.

## Step 4: Implementation plan

Sequenced, granular tasks. For each: Task ID, requirement refs, component and verified file path (mark new files as new), current behavior, proposed change, steps, expected outcome, dependencies, complexity (S/M/L), risks. Order by dependency, tests first where the repo requires it. Note likely merge-conflict hotspots when work is split across epics.

## Step 5: Edge cases and regression

Positive, negative and boundary scenarios: nulls, invalid input, duplicates, concurrency, partial failures, permissions, historical data, integration failures, time zone and DST. Then list existing workflows and **existing tests** that could break, with the regression scenario for each.

## Step 6: QA test plan

Executable cases covering every requirement and acceptance criterion: functional, negative, boundary, API, database, integration, authorization, regression, end to end. Columns: Test ID | Requirement ID | Scenario | Preconditions | Steps | Expected Result | Priority | Automation Candidate. Use the repo's fixed clock and seed data for concrete dates and values. List what is deliberately not tested and why.

## Step 7: Risk and deployment

Dependencies, technical and business risks, unresolved questions, deployment sequence, configuration changes, rollback, post-deployment validation. Respect the repo's release mechanism (flags, redeploys, migrations).

## Step 8: Traceability matrix

Columns: Requirement ID | Requirement | Acceptance Criteria | Impacted Component | Implementation Task | Test Case | Coverage Status.
Statuses: Covered, Partially Covered, Not Covered, Clarification Required, Not Applicable.
Target 100% **traceability** (every requirement has a row). Do not inflate **coverage**: report separately what is not covered or needs clarification.

## Step 9: Independent gap analysis

Re-read the original PRD (and the Jira ticket if one exists) and challenge your own plan: missed requirements, indirect impacts, hidden scenarios, incomplete tests, unsupported assumptions. Update the plan and matrix with what you find before presenting.

## Final output (in this order)

1. Executive summary (lead with source-of-truth conflicts and the largest design gaps)
2. Requirement breakdown
3. Acceptance criteria mapping
4. Existing workflow and code analysis
5. Technical impact
6. File-level implementation tasks
7. Database / API changes
8. Edge cases and regression
9. QA test cases
10. Risk register and open questions
11. Deployment and rollback
12. Traceability matrix
13. Final gap analysis and recommendations

End by stating what you could not verify, and offer next steps (for example refreshing the PRD, or saving the report to a file). Do not begin implementation.
