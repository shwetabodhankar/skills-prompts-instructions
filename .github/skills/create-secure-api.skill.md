# Skill — Create Secure API Endpoint

## Purpose

Generate a new .NET 8 Minimal API endpoint that satisfies the repo's architecture, validation, security, and observability standards on the first try.

## When to Use

- Adding a new endpoint to `src/Api`.
- A developer asks: "add a POST /api/tasks/{id}/something endpoint".
- A new use case is being implemented from scratch.

**Do not** use this skill for refactors (use `06-refactor-for-quality.prompt.md`) or pure read-only queries that don't need a handler (a thin endpoint is fine).

## Inputs Needed

Copilot must ask for these if not supplied:

1. **HTTP method + route** (e.g., `POST /api/tasks/{id}/archive`)
2. **Request shape** (DTO fields + constraints)
3. **Response shape** (DTO fields + success status code)
4. **Failure modes** (e.g., `not found`, `already archived`)
5. **Side effects** (DB writes, domain events)

## Steps

1. **Restate** the endpoint contract in one sentence.
2. **List files** to be created or modified:
   - `Application/Tasks/UseCases/<Name>Command.cs`
   - `Application/Tasks/UseCases/<Name>Handler.cs`
   - `Application/Tasks/UseCases/<Name>Validator.cs`
   - `Api/Endpoints/TasksEndpoints.cs` (modify)
   - `Application.Tests/Tasks/<Name>HandlerTests.cs`
   - `Api.IntegrationTests/Tasks/<Name>EndpointTests.cs`
3. **Generate** the command record, handler, validator, endpoint mapping.
4. **Wire validation** via the endpoint filter or pipeline behavior.
5. **Add structured log** in the handler with the correlation ID flowing automatically through scope.
6. **Add a span** via the `TodoTasks.Api` activity source.
7. **Generate tests:** at least one happy path + one failure path + one validation failure.
8. **Print a validation checklist** the developer can run.

## Output Expectations

- All files compile against the existing solution.
- No new NuGet packages unless absolutely required (and called out).
- Endpoint uses `Results.Problem` / `Results.ValidationProblem` for errors.
- Endpoint declares response types with `.Produces<T>(...)` and `.ProducesValidationProblem()`.
- Tests follow `testing.instructions.md`.

## Validation Checklist

- [ ] `dotnet build` passes.
- [ ] `dotnet test` passes.
- [ ] Endpoint shows up in `/swagger`.
- [ ] Calling with invalid body returns 400 + Problem Details.
- [ ] Calling happy path produces one log line containing the correlation ID.
- [ ] A span named after the use case appears in the local OTLP collector trace.

## Example Invocation

```
Apply the create-secure-api skill.

Endpoint: POST /api/tasks/{id}/archive
Request: empty body
Response: 200 with { id: Guid, archivedAt: DateTimeOffset }
Failures:
- 404 if the task does not exist
- 409 if the task is already archived
Side effects: sets Status = Archived (extend the enum), sets ArchivedAt = now.
```
