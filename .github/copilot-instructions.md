# Repository Copilot Instructions

These instructions apply to ALL files in this repository and define the engineering standards GitHub Copilot must follow when generating code, tests, prompts, or documentation for the **ToDo Tasks Management App** workshop.

> Workshop: *From Prompting to Agentic Engineering: Building a 3-Tier ToDo Tasks App with GitHub Copilot*

---

## 1. Solution Shape

A local-first, 3-tier application:

- **Backend:** .NET 8 Web API (`src/Api`) + Application/Domain/Infrastructure projects (Clean Architecture).
- **Frontend:** React 18 + Vite + TypeScript (`web/`).
- **Database:** SQL Server 2022 running locally via `docker-compose.yml` at the repo root.
- **Tests:** xUnit (+ FluentAssertions, Moq), React Testing Library + Vitest, Playwright e2e.
- **No cloud deployment.** No Azure, AWS, or GCP resources. No `azure.yaml`, no Bicep, no Terraform.

## 2. .NET Clean Architecture Standards

Layer rules (dependencies point inward only):

```
Api  ->  Application  ->  Domain
         Application  ->  Infrastructure (composition root only references Infrastructure)
```

- `Domain` project: entities, value objects, domain events. **No** EF Core, no `HttpContext`, no I/O.
- `Application` project: use cases (MediatR handlers OR thin services), DTOs, validators (FluentValidation), interfaces for repositories.
- `Infrastructure` project: `AppDbContext` (EF Core), repository implementations, migrations, SQL Server provider.
- `Api` project: Minimal API endpoint groups (preferred) or controllers, DI wiring, middleware, Swagger.

Naming:
- Endpoints grouped by aggregate: `/api/tasks`.
- Use `Result<T>` or Problem Details (`RFC 7807`) for errors. **Never** throw raw exceptions across the API boundary.

## 3. Domain Model (ToDo Task)

A `TaskItem` must include:

| Field | Type | Notes |
|---|---|---|
| `Id` | `Guid` | server-generated |
| `Title` | `string` (1..200) | required |
| `Notes` | `string?` (0..2000) | optional |
| `Status` | enum `Active \| Completed` | default `Active` |
| `Priority` | enum `Low \| Medium \| High` | default `Medium` |
| `DueDate` | `DateOnly?` | optional |
| `Tags` | `IReadOnlyCollection<string>` | normalized, lowercase, max 10 |
| `CreatedAt` | `DateTimeOffset` | UTC, set on insert |
| `UpdatedAt` | `DateTimeOffset` | UTC, set on every change |

## 4. API Surface

- `GET    /api/tasks?status=all|active|completed&priority=&tag=`
- `GET    /api/tasks/{id}`
- `POST   /api/tasks`
- `PUT    /api/tasks/{id}`
- `PATCH  /api/tasks/{id}/complete`
- `DELETE /api/tasks/{id}`
- `GET    /health/live` and `GET /health/ready`
- Swagger UI at `/swagger` (Development only).

## 5. React Component Structure

```
web/src/
  app/              # router, providers, layout
  features/tasks/   # feature-scoped: api/, components/, hooks/, types.ts, taskStore.ts
  shared/           # ui primitives, utils, http client
  test/             # test setup, MSW handlers
```

Rules:
- **Function components + hooks only.** No class components.
- **TypeScript strict mode.** No `any` without justification.
- **State:** local state first, then Zustand for cross-cutting (selected filter), `@tanstack/react-query` for server state.
- **Styling:** CSS Modules or Tailwind — pick once, stay consistent.
- One component per file; co-locate `Component.tsx` + `Component.test.tsx`.

## 6. SQL Server (Local) — Docker Compose

- `docker-compose.yml` declares a single `mssql` service using `mcr.microsoft.com/mssql/server:2022-latest`.
- `SA_PASSWORD` is read from `.env` (which is **gitignored**). A `.env.example` ships with a placeholder.
- Connection string in `appsettings.Development.json` only. Production config files **must not** contain credentials.
- Apply EF Core migrations on startup in `Development` only.

## 7. Security

- Validate every inbound DTO with FluentValidation. Reject early with 400 + Problem Details.
- Parameterized queries only (EF Core handles this — never concatenate SQL).
- CORS: allow `http://localhost:5173` in Development, deny-all in other environments.
- Set security headers via middleware: `X-Content-Type-Options`, `Referrer-Policy`, `Content-Security-Policy` (API: `default-src 'none'`).
- **No secrets in source.** No connection strings, API keys, or passwords committed. Use `.env`, user-secrets, or environment variables.
- Sanitize user-supplied tag and note fields before persistence (trim, length-limit, strip control chars).

## 8. Validation

- DTO validation: FluentValidation registered via `AddValidatorsFromAssembly`.
- Endpoint filter or MediatR pipeline behavior runs validation before the handler.
- Frontend mirrors the same rules using `zod` schemas; share field constraints in a single source of truth (`shared/validation`).

## 9. Testing

- **Unit tests (xUnit):** every Application handler, every Domain invariant. Use FluentAssertions. Arrange/Act/Assert with blank lines between sections.
- **Integration tests:** `WebApplicationFactory<Program>` + Testcontainers SQL Server (or sqlite in-memory for speed in CI).
- **Frontend unit tests:** Vitest + React Testing Library. Query by role/label, never by class name.
- **E2E:** Playwright covers the happy path: create → filter → complete → delete.
- Coverage target: 80% lines on Application + Domain. UI: smoke + critical flows only.

## 10. Structured Logging & OpenTelemetry-Friendly Design

- Use `Microsoft.Extensions.Logging` with **Serilog** sink writing JSON to stdout. No `Console.WriteLine`.
- Log messages use **message templates with named properties**, never string interpolation:
  - Good: `_logger.LogInformation("Task {TaskId} completed by {UserId}", id, userId);`
  - Bad: `_logger.LogInformation($"Task {id} completed");`
- Add `OpenTelemetry` packages (`OpenTelemetry.Extensions.Hosting`, `Instrumentation.AspNetCore`, `Instrumentation.EntityFrameworkCore`) wired to the **OTLP exporter pointing to `http://localhost:4317`** — no cloud collector.
- Activity source name: `TodoTasks.Api`. Create custom spans for use-case handlers.
- Metrics: request count, request duration, db query duration.

## 11. Correlation ID Middleware

- Middleware reads `X-Correlation-ID` from the request; if missing, generates `Guid.NewGuid().ToString("N")`.
- Pushes the value into the logging scope (`using (_logger.BeginScope(...))`) and into the current `Activity` as a baggage item.
- Echoes the value back in the response header.

## 12. No Cloud Deployment

- Do not generate Dockerfiles for cloud registries, Kubernetes manifests, Bicep, Terraform, or CI/CD pipelines that deploy.
- Build/test GitHub Actions workflows are fine; **deployment workflows are out of scope.**
- The only container is the local SQL Server in `docker-compose.yml`.

## 13. Local-First Demo Setup

The full local startup sequence must be:

```bash
docker compose up -d                 # SQL Server
dotnet run --project src/Api          # API on http://localhost:5080
npm --prefix web run dev              # Vite on http://localhost:5173
```

No additional services required.

## 14. Style and Conventions

- C#: nullable enabled, file-scoped namespaces, `var` when type is obvious, async/await all the way, no `.Result`/`.Wait()`.
- TS: `strict: true`, `noUncheckedIndexedAccess: true`, ESLint + Prettier defaults.
- Commits: Conventional Commits (`feat:`, `fix:`, `chore:`, `test:`, `docs:`).
- Never invent file paths or NuGet/npm packages. If unsure, stop and ask.

## 15. When Generating Code

Copilot should:
1. Restate the requested change in one sentence before writing code.
2. List the files it will create or modify.
3. Generate code that already satisfies the testing and logging standards above — not a TODO-laden skeleton.
4. End with a short **validation checklist** the developer can run.
