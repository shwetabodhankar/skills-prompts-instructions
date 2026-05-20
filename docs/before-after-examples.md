# Before / After Examples

Pre-baked excerpts you can fall back to if a live demo wobbles. Each pair illustrates one rung of the maturity ladder.

---

## 1. Prompt 01 (Bad) — what Copilot typically produces

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var todos = new List<string>();

app.MapGet("/todos", () => todos);
app.MapPost("/todos", (string t) => { todos.Add(t); return Results.Ok(); });

app.Run();
```

**Problems to call out (5 of them):**
1. No persistence — restart loses data.
2. No DTO — accepts a raw string.
3. No validation.
4. No project layout — single file.
5. No tests, no logging, no error handling.

---

## 2. Prompt 02 (Contextual) — what good output looks like

File list Copilot should produce:

```
src/
  Api/
    Api.csproj
    Program.cs
    Endpoints/TasksEndpoints.cs
    appsettings.Development.json
  Application/
    Application.csproj
    Tasks/UseCases/CreateTaskCommand.cs
    Tasks/UseCases/CreateTaskHandler.cs
    Tasks/UseCases/CreateTaskValidator.cs
    Common/Result.cs
  Domain/
    Domain.csproj
    Tasks/TaskItem.cs
    Tasks/TaskStatus.cs
    Tasks/Priority.cs
  Infrastructure/
    Infrastructure.csproj
    Persistence/AppDbContext.cs
    Persistence/TaskRepository.cs
```

Excerpt — `CreateTaskValidator.cs`:

```csharp
public sealed class CreateTaskValidator : AbstractValidator<CreateTaskCommand>
{
    public CreateTaskValidator()
    {
        RuleFor(x => x.Title).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Notes).MaximumLength(2000);
        RuleFor(x => x.Tags).Must(t => t == null || t.Count <= 10)
            .WithMessage("At most 10 tags allowed.");
    }
}
```

Excerpt — endpoint mapping:

```csharp
group.MapPost("/", async (CreateTaskCommand cmd, IMediator mediator, CancellationToken ct) =>
{
    var result = await mediator.Send(cmd, ct);
    return result.IsSuccess
        ? Results.Created($"/api/tasks/{result.Value.Id}", result.Value)
        : Results.ValidationProblem(result.Error.ToDictionary());
})
.Produces<TaskDto>(StatusCodes.Status201Created)
.ProducesValidationProblem();
```

---

## 3. Prompt 03 (Repo Instructions) — the "for free" additions

Same shape as Prompt 02, **plus** these without being asked:

### Correlation ID Middleware (from `copilot-instructions.md` §11)

```csharp
public sealed class CorrelationIdMiddleware
{
    private const string HeaderName = "X-Correlation-ID";
    private readonly RequestDelegate _next;
    private readonly ILogger<CorrelationIdMiddleware> _logger;

    public CorrelationIdMiddleware(RequestDelegate next, ILogger<CorrelationIdMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task Invoke(HttpContext context)
    {
        var id = context.Request.Headers.TryGetValue(HeaderName, out var v) && !string.IsNullOrWhiteSpace(v)
            ? v.ToString()
            : Guid.NewGuid().ToString("N");

        context.Items["CorrelationId"] = id;
        Activity.Current?.SetBaggage("correlation.id", id);
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[HeaderName] = id;
            return Task.CompletedTask;
        });

        using (_logger.BeginScope(new Dictionary<string, object> { ["CorrelationId"] = id }))
        {
            await _next(context);
        }
    }
}
```

### OpenTelemetry wiring (from `observability.instructions.md`)

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService("TodoTasks.Api"))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddSource("TodoTasks.Api")
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://localhost:4317")))
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://localhost:4317")));
```

### Health Checks

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>("sql-server");

app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = _ => false });
app.MapHealthChecks("/health/ready");
```

---

## 4. Prompt 04 (React) — feature folder layout

```
web/src/features/tasks/
  api/
    tasksApi.ts        // useTasks, useCreateTask, useCompleteTask, useDeleteTask
    keys.ts            // export const taskKeys = { all: ['tasks'] as const, list: (f) => ['tasks', f] }
  components/
    TaskList.tsx
    TaskList.test.tsx
    TaskListItem.tsx
    NewTaskForm.tsx
    NewTaskForm.test.tsx
    FilterBar.tsx
  hooks/
    useCompleteTask.ts
  taskStore.ts         // Zustand: { filter, setFilter }
  types.ts
  schemas.ts           // zod
```

Excerpt — `shared/http.ts` correlation ID injection:

```ts
export async function http<T>(path: string, init: RequestInit = {}): Promise<T> {
  const correlationId = crypto.randomUUID();
  const res = await fetch(`${BASE_URL}${path}`, {
    ...init,
    headers: {
      'Content-Type': 'application/json',
      'X-Correlation-ID': correlationId,
      ...(init.headers ?? {}),
    },
  });
  if (!res.ok) throw await HttpError.from(res);
  return res.status === 204 ? (undefined as T) : ((await res.json()) as T);
}
```

---

## 5. Prompt 05 (Tests) — what "good tests" look like

Backend:

```csharp
public class CreateTaskHandlerTests
{
    [Fact]
    public async Task Handle_ValidCommand_PersistsTaskAndReturnsId()
    {
        var repo = new Mock<ITaskRepository>();
        var clock = new FixedClock(DateTimeOffset.Parse("2026-01-01T00:00:00Z"));
        var handler = new CreateTaskHandler(repo.Object, clock);
        var command = new CreateTaskCommand("Buy milk", null, Priority.Medium, null, Array.Empty<string>());

        var result = await handler.Handle(command, CancellationToken.None);

        result.IsSuccess.Should().BeTrue();
        repo.Verify(r => r.AddAsync(It.Is<TaskItem>(t => t.Title == "Buy milk"), It.IsAny<CancellationToken>()), Times.Once);
    }
}
```

Frontend:

```tsx
it('disables submit when title is empty', async () => {
  renderWithProviders(<NewTaskForm />);

  const submit = screen.getByRole('button', { name: /create task/i });

  expect(submit).toBeDisabled();
});
```

---

## 6. Prompt 07 (Agent) — expected file diff (high level)

```
modified:   src/Domain/Tasks/TaskItem.cs                # adds Complete() guard for overdue path
new file:   src/Application/Tasks/UseCases/CompleteOverdueTasksCommand.cs
new file:   src/Application/Tasks/UseCases/CompleteOverdueTasksHandler.cs
modified:   src/Application/Common/ITaskRepository.cs    # + CompleteOverdueAsync
modified:   src/Infrastructure/Persistence/TaskRepository.cs
modified:   src/Api/Endpoints/TasksEndpoints.cs          # + bulk-complete-overdue
new file:   tests/Application.Tests/Tasks/CompleteOverdueTasksHandlerTests.cs
new file:   tests/Api.IntegrationTests/Tasks/BulkCompleteOverdueEndpointTests.cs
modified:   web/src/features/tasks/api/tasksApi.ts       # + useCompleteOverdue
modified:   web/src/features/tasks/components/FilterBar.tsx
new file:   web/src/features/tasks/components/FilterBar.test.tsx
modified:   e2e/tasks.spec.ts                            # + overdue scenario
```

---

## 7. Prompt 08 (Review) — expected findings table shape

| Severity | File | Line | Issue | Suggested Fix | Rule |
|---|---|---|---|---|---|
| major | `src/Infrastructure/Persistence/TaskRepository.cs` | 42 | `CompleteOverdueAsync` loads all matching rows before update | Use `ExecuteUpdateAsync` to avoid round-trip | `backend.instructions.md §Persistence` |
| minor | `web/src/features/tasks/components/FilterBar.tsx` | 18 | Button visibility uses cached list count without `useMemo` | Memoize derived count | `frontend.instructions.md §Component Rules` |
| nit | `src/Application/Tasks/UseCases/CompleteOverdueTasksHandler.cs` | 27 | Log line uses present tense; repo style uses past tense for completed events | "Completed {Count} overdue tasks" | `observability.instructions.md §Logging` |

Verdict: **approve-with-comments** — no blockers; fix the `ExecuteUpdate` major before merge.
