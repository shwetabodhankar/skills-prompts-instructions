# Skill — Generate Tests

## Purpose

Produce high-signal tests across backend (xUnit) and frontend (Vitest + RTL + Playwright) that match `testing.instructions.md` — no boilerplate, no flake.

## When to Use

- After adding or changing a use case, endpoint, component, or hook.
- When test coverage on Application/Domain drops below 80%.
- When converting an exploratory script into a regression test.

**Do not** use this skill to add snapshot tests, to test framework code, or to generate tests for code that does not yet exist.

## Inputs Needed

1. **Target file(s) or symbol(s)** to test.
2. **Test layer** (unit / integration / E2E) — or "all relevant layers".
3. **Known edge cases** the developer wants covered.

## Steps

1. Read the target file(s) and adjacent types.
2. List the **behaviors** (not methods) to cover:
   - Happy path
   - Each documented failure mode
   - One boundary case (empty, max length, null where allowed)
3. For backend:
   - Add `<Layer>.Tests` project if missing.
   - Use `Moq` for owned interfaces only; never mock value objects.
   - Use FluentAssertions.
4. For integration:
   - Use `WebApplicationFactory<Program>` with a shared collection fixture.
   - Use Testcontainers SQL Server; reset state via API helper.
5. For frontend:
   - Use `renderWithProviders`.
   - Query by role/label; avoid `data-testid` unless necessary.
   - For server interactions, use MSW handlers from `src/test/handlers.ts`.
6. For Playwright:
   - Use the shared `webServer` config; do not spawn servers in tests.
   - Use API helper to seed state, UI to verify.
7. Print test names + a one-line intent for each before generating bodies.
8. Run the relevant test command and report pass/fail.

## Output Expectations

- Tests compile and pass.
- No `Thread.Sleep`, no `waitForTimeout`, no class-name selectors.
- Tests cover behaviors, not implementation details.
- Naming: `Method_Scenario_ExpectedOutcome` (C#) or `it('does X when Y', ...)` (TS).

## Validation Checklist

- [ ] All generated tests pass on first run.
- [ ] No test depends on another test's side effect.
- [ ] No production code was changed to make a test pass.
- [ ] Coverage on the targeted file rose (`dotnet test /p:CollectCoverage=true` or `vitest --coverage`).

## Example Invocation

```
Apply the generate-tests skill to src/Application/Tasks/UseCases/CreateTaskHandler.cs.
Cover happy path, title-too-long, title-empty, and repository-throws.
Add an integration test for the POST /api/tasks endpoint covering 201 and 400.
```
