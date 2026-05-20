# Skill — Add Observability to a Handler or Endpoint

## Purpose

Retrofit (or initially fit) structured logging, correlation ID flow, and OpenTelemetry spans/metrics into a backend code path so it matches `observability.instructions.md`.

## When to Use

- After generating a new handler that lacks logging/tracing.
- When refactoring legacy code that uses `Console.WriteLine` or interpolated log strings.
- When a new external dependency (DB, HTTP client) is added and needs instrumentation.

**Do not** use this skill to add logging to test code or to wrap third-party libraries that already emit OTel signals.

## Inputs Needed

1. **Target handler/endpoint/middleware file**.
2. **Business events** worth logging (e.g., "task created", "bulk complete failed").
3. **External calls** in the path (DB, HTTP, queue).

## Steps

1. Read the target file and identify:
   - Existing log calls (flag any interpolation or `Console.*`).
   - Boundaries that deserve spans (entry into handler, DB call, external HTTP).
2. Ensure `ILogger<T>` is injected, not `Log.Logger`.
3. Replace interpolated logs with message templates + named properties.
4. Add one **Information** log per business event with stable property names (`TaskId`, `Priority`, `ElapsedMs`).
5. Add a custom span using the `TodoTasks.Api` `ActivitySource`:
   ```csharp
   using var span = ActivitySources.Api.StartActivity("UseCaseName");
   span?.SetTag("task.id", id);
   ```
6. Verify correlation ID flows: confirm middleware is registered and that the scope wraps the request.
7. If a new metric is needed (counter, histogram), register it in `Telemetry.cs` and record it once per relevant event.
8. Update or add tests that assert log output / span creation if behavior depends on it (rare — usually verify by running the app + OTLP collector).

## Output Expectations

- No `Console.*` or string-interpolated log calls remain in the file.
- Every business event emits one log line with the correlation ID present.
- Every handler creates at least one span.
- New metrics, if any, are documented in a short comment at the registration site.

## Validation Checklist

- [ ] `dotnet build` passes.
- [ ] `grep -nE 'Console\.|LogInformation\(\$"' src/` returns no hits in the targeted file.
- [ ] Running the API and curling the endpoint produces a JSON log line containing the correlation ID.
- [ ] A trace appears in the local OTLP collector with the expected span name.

## Example Invocation

```
Apply the add-observability skill to src/Application/Tasks/UseCases/CompleteOverdueTasksHandler.cs.
Business events: "overdue tasks completed" with CompletedCount and ElapsedMs.
External calls: one EF Core ExecuteUpdate.
```
