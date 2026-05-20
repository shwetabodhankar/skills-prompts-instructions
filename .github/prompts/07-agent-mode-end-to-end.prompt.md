---
mode: agent
---

# Prompt 07 — Agent Mode: End-to-End Feature

> **Demo purpose:** Show **Agent mode** executing a multi-step feature across backend + frontend + tests, using terminal tools to verify itself.

## Goal

Add a new feature end-to-end: **"Bulk complete all overdue tasks"**.

This touches:
- Domain (new use case)
- Application (handler + validator)
- Api (new endpoint `POST /api/tasks/bulk-complete-overdue`)
- Infrastructure (repository method)
- Frontend (button on FilterBar, react-query mutation, optimistic UI)
- Tests (unit + integration + E2E)

## Pre-step

- Switch Copilot to **Agent mode**.
- Ensure SQL Server is running: `docker compose up -d`.
- Ensure the solution builds: `dotnet build`.

## Requirements

Paste this:

```
Implement the "Bulk Complete Overdue" feature end-to-end.

Backend:
- New endpoint POST /api/tasks/bulk-complete-overdue
- Returns 200 with { completedCount: number, completedIds: Guid[] }
- "Overdue" = Status == Active AND DueDate < today (server local date, UTC).
- Add CompleteOverdueTasksHandler in Application.
- Add ITaskRepository.CompleteOverdueAsync(CancellationToken) in Infrastructure with a single EF Core ExecuteUpdate call.
- Emit one structured log line with the count and correlation ID.
- Add integration test: seed 3 overdue + 2 active future + 1 completed, call endpoint, assert count==3 and DB rows updated.

Frontend:
- Add a "Complete overdue" button to FilterBar, visible only when there is at least one overdue task in the cached list.
- On click, call the endpoint via react-query mutation, then invalidate the tasks query.
- Show a toast with the completed count.
- Add a Vitest test for the button visibility logic.

E2E:
- Extend the Playwright spec: seed an overdue task, click "Complete overdue", assert it moves to Completed filter.

Then run: dotnet build, dotnet test, npm --prefix web test, and report results.
Fix any failures before finishing.
```

## Expected Output

The agent should:
1. Plan the change (list of files).
2. Edit backend files.
3. Run `dotnet build` and fix errors.
4. Edit frontend files.
5. Run `npm --prefix web test` and fix errors.
6. Run `dotnet test` and fix any integration test issues.
7. Summarize what was added and how to verify manually.

## Validation Checklist

- [ ] All three test suites pass.
- [ ] Endpoint is reachable via `curl -X POST http://localhost:5080/api/tasks/bulk-complete-overdue`.
- [ ] Button appears only when overdue tasks exist.
- [ ] Correlation ID is in the log line.
- [ ] No DB round-trip per task — single `ExecuteUpdate`.

## Talking Points

- "Notice the agent ran the build itself, saw the error, and fixed it. That's the agentic loop."
- "Same standards, same instructions — but now Copilot is the developer, not the assistant."
- "Human stays in the loop for review, not for typing."
