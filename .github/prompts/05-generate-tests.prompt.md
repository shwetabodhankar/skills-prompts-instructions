---
mode: edit
---

# Prompt 05 — Generate Tests Across the Stack

> **Demo purpose:** Show how `testing.instructions.md` plus the `generate-tests` skill yield consistent, high-value tests instead of brittle scaffolding.

## Goal

Generate xUnit unit + integration tests for the backend and Vitest tests for the frontend, plus one Playwright happy-path E2E.

## Pre-step

- Switch to **Edit mode** (so files get written, not just chatted).
- Attach `.github/instructions/testing.instructions.md` and `.github/skills/generate-tests.skill.md`.

## Requirements

Paste this into the chat:

```
Apply the generate-tests skill.

Targets:
1. Backend: tests for CreateTaskHandler, CompleteTaskHandler, and the TaskItem invariants. Add one integration test using WebApplicationFactory<Program> + Testcontainers SQL Server for POST /api/tasks happy path + 400 validation path.
2. Frontend: Vitest + RTL tests for NewTaskForm (validation), TaskList (filtering), and useCompleteTask hook (optimistic update + rollback on error).
3. E2E: One Playwright spec that creates a task, filters to Active, completes it, filters to Completed, deletes it.

Use FluentAssertions on backend.
No snapshot tests on the frontend.
```

## Expected Output

- `tests/Application.Tests/` with handler tests.
- `tests/Domain.Tests/` with invariant tests.
- `tests/Api.IntegrationTests/` with `WebApplicationFactory` fixture.
- `web/src/features/tasks/**/*.test.tsx` co-located unit tests.
- `e2e/tasks.spec.ts` Playwright file + `playwright.config.ts`.

## Validation Checklist

- [ ] `dotnet test` passes locally.
- [ ] `npm --prefix web test` passes.
- [ ] `npx playwright test` passes against the running stack.
- [ ] No test uses `Thread.Sleep` or arbitrary waits — all waits are awaited assertions / `findBy*`.
- [ ] No tests query by CSS class.

## Talking Points

- "Tests were generated against the **existing** code, not stubs."
- "Notice they enforce the same invariants the domain entity enforces — single source of truth."
