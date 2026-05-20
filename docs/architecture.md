# Architecture

The target application produced live during the workshop.

## High-Level View

```mermaid
flowchart LR
  User[Browser] -->|HTTP + X-Correlation-ID| Web[React + Vite\n:5173]
  Web -->|fetch /api/tasks| Api[.NET 8 Web API\n:5080]
  Api -->|EF Core| Sql[(SQL Server 2022\nlocal, docker compose)]
  Api -.OTLP.-> Otel[(Local OTel collector\n:4317, optional)]
```

- **Web** — React 18 + Vite + TypeScript. Static SPA, no SSR.
- **API** — .NET 8 Minimal APIs, Clean Architecture, EF Core 8.
- **DB** — SQL Server 2022 in Docker Compose, local only.
- **Telemetry** — optional local OpenTelemetry collector at `localhost:4317`. The API runs fine without it (exporter failures logged once and dropped).

## Backend Layering

```mermaid
flowchart TD
  Api --> Application
  Api --> Infrastructure
  Application --> Domain
  Infrastructure --> Application
  Infrastructure --> Domain
```

Dependency rule: arrows point inward. `Domain` depends on nothing. `Api` is the composition root.

## Request Lifecycle (POST /api/tasks)

```mermaid
sequenceDiagram
  participant Client
  participant CID as CorrelationIdMiddleware
  participant Sec as SecurityHeadersMiddleware
  participant Endpoint as Minimal API endpoint
  participant Val as FluentValidation filter
  participant Handler as CreateTaskHandler
  participant Repo as TaskRepository (EF Core)
  participant Db as SQL Server

  Client->>CID: POST /api/tasks (X-Correlation-ID?)
  CID->>Sec: scope opened, header set
  Sec->>Endpoint: response headers added
  Endpoint->>Val: bind CreateTaskCommand
  Val-->>Client: 400 ValidationProblem (if invalid)
  Val->>Handler: command
  Handler->>Repo: AddAsync(entity, ct)
  Repo->>Db: INSERT
  Db-->>Repo: rowcount=1
  Repo-->>Handler: TaskItem
  Handler-->>Endpoint: Result<TaskDto>
  Endpoint-->>Client: 201 Created + Location + X-Correlation-ID
```

## Folder Layout (after full live build)

```
/
├── docker-compose.yml          # SQL Server 2022
├── .env.example                # SA_PASSWORD placeholder
├── TodoTasks.sln
├── src/
│   ├── Api/
│   ├── Application/
│   ├── Domain/
│   └── Infrastructure/
├── tests/
│   ├── Domain.Tests/
│   ├── Application.Tests/
│   └── Api.IntegrationTests/
├── web/
│   └── src/
│       ├── app/
│       ├── features/tasks/
│       ├── shared/
│       └── test/
├── e2e/
│   └── tasks.spec.ts
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   ├── prompts/
│   └── skills/
└── docs/
```

## Local Endpoints

| URL | Purpose |
|---|---|
| `http://localhost:5173` | React app |
| `http://localhost:5080/swagger` | Swagger UI (Development) |
| `http://localhost:5080/health/live` | Liveness probe |
| `http://localhost:5080/health/ready` | Readiness probe (checks DB) |
| `localhost:1433` | SQL Server (sa / `.env`) |
| `http://localhost:4317` | OTLP gRPC (optional) |

## Configuration

- `appsettings.json` ships defaults safe to commit (no secrets).
- `appsettings.Development.json` holds the **local** SQL Server connection string only.
- `web/.env.development` exposes `VITE_API_BASE_URL=http://localhost:5080`.
- Repo `.env` (gitignored) holds `SA_PASSWORD` for the SQL Server container.

## What's Intentionally Excluded

- No Azure, AWS, GCP resources.
- No Bicep, Terraform, Pulumi.
- No Kubernetes manifests.
- No deployment pipelines.
- No authentication/authorization (the demo is single-user, local-only).
- No multi-tenancy.

These exclusions keep the workshop's surface area small enough to demo in 60 minutes while still landing the prompting-to-agentic narrative.
