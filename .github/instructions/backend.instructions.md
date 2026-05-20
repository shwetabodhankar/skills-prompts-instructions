---
applyTo: "src/**/*.cs"
---

# Backend Instructions (.NET 8 Clean Architecture)

These rules apply automatically whenever a C# file under `src/` is in context.

## Projects & References

```
src/
  Api/             -> Application, Infrastructure
  Application/     -> Domain
  Infrastructure/  -> Application, Domain
  Domain/          -> (none)
```

- `Domain` is dependency-free. No EF Core, no `Microsoft.AspNetCore.*`, no JSON attributes.
- `Application` defines interfaces; `Infrastructure` implements them.
- `Api` is the composition root.

## Endpoints

- Prefer **Minimal APIs** grouped by aggregate:
  ```csharp
  var tasks = app.MapGroup("/api/tasks").WithTags("Tasks");
  tasks.MapGet("/", GetTasks);
  tasks.MapPost("/", CreateTask);
  ```
- Every endpoint must declare its produced response types via `.Produces<T>(StatusCodes.Status200OK)` and `.ProducesValidationProblem()`.
- Errors: return `Results.Problem(...)` or `Results.ValidationProblem(...)`. **Never** throw across the API boundary.

## Use Cases

- One handler per use case under `Application/Tasks/UseCases/`.
- Pattern: `CreateTaskCommand` (record) + `CreateTaskHandler` + `CreateTaskValidator`.
- Handler returns `Result<TaskDto>` (success or failure with reason).

## Persistence

- EF Core 8 + SQL Server provider.
- `AppDbContext` in `Infrastructure/Persistence`.
- Migrations live in `Infrastructure/Persistence/Migrations`.
- Repositories expose intent-revealing methods (`CompleteOverdueAsync`), not generic `IRepository<T>`.
- Use `ExecuteUpdateAsync` / `ExecuteDeleteAsync` for bulk operations.

## DI Wiring

- Each project exposes an extension: `AddApplication(...)`, `AddInfrastructure(...)`, `AddApi(...)`.
- `Program.cs` is short: configure → build → middleware → map → run.

## Async

- All I/O is `async`. No `.Result`, no `.Wait()`.
- Accept and pass `CancellationToken` through handler signatures.

## Nullable & Style

- `<Nullable>enable</Nullable>` in every csproj.
- File-scoped namespaces.
- `var` when the right-hand side makes the type obvious; explicit types for public API signatures.

## Forbidden

- `Console.WriteLine`, `DateTime.Now` (use `DateTimeOffset.UtcNow` or `TimeProvider`).
- `dynamic`, reflection-based mapping in hot paths.
- Throwing `Exception` to signal validation — use `Result` or Problem Details.
