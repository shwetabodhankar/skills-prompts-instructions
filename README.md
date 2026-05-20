# From Prompting to Agentic Engineering

> **Workshop:** Building a 3-Tier ToDo Tasks App with GitHub Copilot
> **Duration:** 60 minutes
> **Audience:** Enterprise developers, tech leads, architects

This repository is a **workshop starter**. It deliberately contains **no application source code** — the app is generated **live** during the workshop to demonstrate the maturity progression from prompting to agentic engineering with GitHub Copilot.

What ships here:

- `.github/copilot-instructions.md` — the repo's engineering standards.
- `.github/instructions/` — auto-attached, layer-scoped rules.
- `.github/prompts/` — ten copy-paste-ready demo prompts.
- `.github/skills/` — reusable procedures Copilot can apply on demand.
- `docs/` — speaker script, runbook, pitch, architecture, before/after, troubleshooting.

---

## The Maturity Ladder

| Stage | What changes | Prompt file |
|---|---|---|
| 1. Prompting | One-line wishful prompts | [`01-bad-backend.prompt.md`](.github/prompts/01-bad-backend.prompt.md) |
| 2. Contextual prompting | Stack + shape + constraints in the prompt | [`02-good-backend.prompt.md`](.github/prompts/02-good-backend.prompt.md) |
| 3. Repo instructions | Standards live in `.github/` and travel with the code | [`03-add-instructions.prompt.md`](.github/prompts/03-add-instructions.prompt.md) |
| 4. Multi-file edits | Edit mode applies changes across the tree | [`04-create-react-frontend.prompt.md`](.github/prompts/04-create-react-frontend.prompt.md) |
| 5. Skills | Reusable procedures (tests, observability, reviews) | [`05-generate-tests.prompt.md`](.github/prompts/05-generate-tests.prompt.md) |
| 6. Refactor on standard | The same rules clean up legacy code | [`06-refactor-for-quality.prompt.md`](.github/prompts/06-refactor-for-quality.prompt.md) |
| 7. Agent mode | Copilot edits, builds, tests, fixes in a loop | [`07-agent-mode-end-to-end.prompt.md`](.github/prompts/07-agent-mode-end-to-end.prompt.md) |
| 8. Code review (Ask) | The same rules grade the generated code | [`08-code-review.prompt.md`](.github/prompts/08-code-review.prompt.md) |
| 9. Agent-mode review | Agent runs build + tests + writes `REVIEW.md` | [`09-agent-code-review.prompt.md`](.github/prompts/09-agent-code-review.prompt.md) |
| 10. Agent-mode diagrams | Agent reads source + generates Mermaid architecture | [`10-agent-architecture-diagrams.prompt.md`](.github/prompts/10-agent-architecture-diagrams.prompt.md) |

---

## What Gets Built Live

A local-first **ToDo Tasks Management App**:

- **Backend:** .NET 8 Web API, Clean Architecture (Api / Application / Domain / Infrastructure).
- **Frontend:** React 18 + Vite + TypeScript.
- **Database:** SQL Server 2022 in Docker Compose (local only).
- **Tests:** xUnit + FluentAssertions, Vitest + React Testing Library, Playwright.
- **Observability:** Serilog JSON, correlation-ID middleware, OpenTelemetry (OTLP → `localhost:4317`).
- **Health checks** at `/health/live` and `/health/ready`.
- **Swagger** at `/swagger` (Development only).

Business capabilities generated during the demo:

1. Create / update / complete / delete tasks
2. List + filter by status (All / Active / Completed)
3. Priority (Low / Medium / High), due date, tags, notes
4. Audit fields (`createdAt`, `updatedAt`)
5. Bulk "complete overdue" feature (added in Agent-mode demo)

> No cloud deployment. No Azure / AWS / GCP. No Bicep / Terraform. Local-only.

---

## Repository Layout

```
.
├── .github/
│   ├── copilot-instructions.md
│   ├── instructions/
│   │   ├── backend.instructions.md
│   │   ├── frontend.instructions.md
│   │   ├── testing.instructions.md
│   │   ├── security.instructions.md
│   │   └── observability.instructions.md
│   ├── prompts/
│   │   ├── 01-bad-backend.prompt.md
│   │   ├── 02-good-backend.prompt.md
│   │   ├── 03-add-instructions.prompt.md
│   │   ├── 04-create-react-frontend.prompt.md
│   │   ├── 05-generate-tests.prompt.md
│   │   ├── 06-refactor-for-quality.prompt.md
│   │   ├── 07-agent-mode-end-to-end.prompt.md
│   │   ├── 08-code-review.prompt.md
│   │   ├── 09-agent-code-review.prompt.md
│   │   └── 10-agent-architecture-diagrams.prompt.md
│   └── skills/
│       ├── create-secure-api.skill.md
│       ├── generate-tests.skill.md
│       ├── add-observability.skill.md
│       ├── create-react-feature.skill.md
│       └── review-code.skill.md
├── docs/
│   ├── workshop-script.md
│   ├── live-demo-runbook.md
│   ├── talking-pitch.md
│   ├── before-after-examples.md
│   ├── architecture.md
│   └── troubleshooting.md
└── README.md
```

---

## Running the Workshop

1. **Prep:** read [`docs/live-demo-runbook.md`](docs/live-demo-runbook.md) end-to-end and run every demo once on your machine.
2. **Stage:** follow [`docs/workshop-script.md`](docs/workshop-script.md) for timing and speaker notes.
3. **Recover:** if anything wobbles live, fall back to [`docs/before-after-examples.md`](docs/before-after-examples.md) and the troubleshooting guide.

### Local prerequisites

- VS Code with the GitHub Copilot extension (Agent mode enabled).
- .NET 8 SDK.
- Node 20+ and npm (or pnpm).
- Docker Desktop.
- `npx playwright install` once, for E2E browsers.

### The local-first startup sequence (after the live build)

```bash
docker compose up -d                 # SQL Server
dotnet run --project src/Api          # API on http://localhost:5080
npm --prefix web run dev              # Vite on http://localhost:5173
```

---

## Adapting to Your Stack

This repo is a template. To reuse it:

1. Fork.
2. Rewrite `.github/copilot-instructions.md` for your stack (Java/Spring, Python/FastAPI, Node/Nest — same shape).
3. Mirror the layer-scoped files under `.github/instructions/` with appropriate `applyTo` globs.
4. Keep the prompts and skills — the structure ports cleanly; only the snippets inside need updating.
5. Rehearse with [`docs/live-demo-runbook.md`](docs/live-demo-runbook.md).

---

## Key Documents

- [Workshop Script](docs/workshop-script.md) — 60-minute agenda, speaker notes, what to paste.
- [Live Demo Runbook](docs/live-demo-runbook.md) — pre-flight, sequence, cleanup, failure modes.
- [Talking Pitch](docs/talking-pitch.md) — 30 / 90 second pitches and counterpoints.
- [Before / After Examples](docs/before-after-examples.md) — pre-baked output to fall back to.
- [Architecture](docs/architecture.md) — diagrams and folder layout of the generated app.
- [Troubleshooting](docs/troubleshooting.md) — recovery for Copilot, .NET, React, Docker, tests.

---

## License

This workshop content is provided for educational use. Adapt freely for internal enablement.
