---
applyTo: "**/*.{cs,ts,tsx}"
---

# Testing Instructions

Applies to every test file in the repo.

## Backend — xUnit

- Project naming: `<Layer>.Tests` (e.g., `Application.Tests`).
- Use **FluentAssertions** for all assertions.
- Use **Moq** only for interfaces owned by the project under test. Do not mock concrete classes.
- Test class names: `<SubjectUnderTest>Tests`. Method names: `Method_Scenario_ExpectedOutcome`.
- AAA layout with **blank lines** separating Arrange / Act / Assert.

```csharp
[Fact]
public async Task Handle_TitleMissing_ReturnsValidationFailure()
{
    var handler = new CreateTaskHandler(_repo.Object, _clock);
    var command = new CreateTaskCommand(Title: "", Priority: Priority.Medium);

    var result = await handler.Handle(command, CancellationToken.None);

    result.IsFailure.Should().BeTrue();
    result.Error.Code.Should().Be("Task.TitleRequired");
}
```

## Backend — Integration

- `WebApplicationFactory<Program>` per test class, in a shared collection fixture.
- DB: **Testcontainers** SQL Server in CI; allow in-memory provider only for the Application layer.
- Each test runs inside a transaction that is rolled back (or uses a unique schema).

## Frontend — Vitest + RTL

- `describe('Component', () => { it('does X', ...) })` style.
- Query priority: `getByRole` > `getByLabelText` > `getByText` > `getByTestId` (last resort).
- Wrap renders that need providers in a `renderWithProviders` helper (QueryClientProvider, MemoryRouter).
- MSW handlers live in `src/test/handlers.ts`; override per-test with `server.use(...)`.

## E2E — Playwright

- One spec per critical user journey, not per component.
- Use the project's `webServer` config to boot Vite + API.
- Selectors: `getByRole`, `getByLabel`. Avoid `locator('.some-class')`.
- Each spec resets DB state via an API helper, not a SQL script.

## Forbidden

- `Thread.Sleep`, `await page.waitForTimeout(ms)`, arbitrary delays.
- Snapshot tests for React components (too brittle for live demos).
- Hitting real external services from any test.
- Tests that depend on test execution order.

## Coverage Targets

- `Application` + `Domain`: ≥ 80% lines.
- `Api`: smoke + happy path + one validation failure per endpoint.
- `web/`: components with logic must have at least one behavioral test; pure presentational components do not require tests.
