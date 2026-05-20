---
applyTo: "src/**/*.cs"
---

# Observability Instructions

Backend observability is **non-negotiable** in this repo. Generated code must include it from the first commit.

## Logging

- Provider: **Serilog**, configured in `Program.cs` via `UseSerilog((ctx, cfg) => cfg.ReadFrom.Configuration(ctx.Configuration).WriteTo.Console(new JsonFormatter()))`.
- Inject `ILogger<T>` — never `Log.Logger` static.
- **Message templates only**:
  - ✅ `_logger.LogInformation("Task {TaskId} completed in {ElapsedMs} ms", id, elapsed);`
  - ❌ `_logger.LogInformation($"Task {id} completed in {elapsed} ms");`
- Log levels:
  - `Information` — business events (task created, completed, deleted).
  - `Warning` — recoverable issues (validation failure, 404).
  - `Error` — unexpected exceptions only.
  - `Debug` — handler entry/exit, off in Production.

## Correlation ID

- Middleware `CorrelationIdMiddleware`:
  1. Reads `X-Correlation-ID`; if missing, generates `Guid.NewGuid().ToString("N")`.
  2. Stores on `HttpContext.Items["CorrelationId"]`.
  3. Opens a logging scope `using (_logger.BeginScope(new Dictionary<string,object>{["CorrelationId"]=id}))`.
  4. Adds it as baggage on `Activity.Current`.
  5. Echoes header on the response.
- Registered **before** routing.

## OpenTelemetry

- Packages: `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.Http`, `OpenTelemetry.Instrumentation.EntityFrameworkCore`, `OpenTelemetry.Exporter.OpenTelemetryProtocol`.
- Wiring:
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
- Custom spans in use-case handlers:
  ```csharp
  private static readonly ActivitySource _activity = new("TodoTasks.Api");
  using var span = _activity.StartActivity("CreateTask");
  span?.SetTag("task.priority", command.Priority.ToString());
  ```

## Health Checks

- `GET /health/live` — process is up. Returns 200 with no DB check.
- `GET /health/ready` — DB reachable + migrations applied. Uses `AddDbContextCheck<AppDbContext>()`.

## What "Done" Looks Like

- Every endpoint produces a span with the correlation ID as baggage.
- Every business event produces one structured log line.
- `/health/ready` returns 503 if SQL Server is down.
- Stopping the OTLP collector does not crash the app — exporter failures are logged once and dropped.
