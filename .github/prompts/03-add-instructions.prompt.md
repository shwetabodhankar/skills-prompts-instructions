---
mode: ask
---

# Prompt 03 — Adding Repo-Level Instructions

> **Demo purpose:** Show that `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md` files turn one-off prompt engineering into **team-wide engineering standards**. The same short prompt now produces enterprise-shaped output, automatically.

## Goal

Regenerate the same backend skeleton using a **deliberately short** prompt, relying on repo instructions to supply all the context.

## Pre-step (do this live in front of the audience)

1. Open `.github/copilot-instructions.md` — scroll through it briefly.
2. Open `.github/instructions/backend.instructions.md`.
3. Show the `applyTo` glob — explain that this auto-attaches when matching files are in context.

## Context

Repo instructions are now in place. We should be able to drop most of the prompt.

## Requirements

Paste this into Copilot Chat (Ask mode):

```
Generate the .NET 8 Web API for the ToDo Tasks app following the repo conventions.
Start with: solution file, the four projects, TaskItem entity, CreateTask + CompleteTask use cases, and Program.cs wiring (Serilog, Swagger, correlation ID middleware, health checks, EF Core SQL Server).
End with the validation checklist.
```

## Constraints

- Do NOT restate the architecture rules in the prompt — the repo instructions should carry them.
- Do NOT specify package versions — instructions say .NET 8 / EF Core 8.

## Expected Output

The output should match Prompt 02 in quality, **but the prompt is one-tenth the length**. Additional improvements should appear "for free":

- Correlation ID middleware (from `copilot-instructions.md` §11).
- Structured logging using message templates (§10).
- Problem Details + `Result<T>` pattern (§2).
- `appsettings.Development.json` with the local SQL Server connection string only.

## Validation Checklist

- [ ] Output references the conventions ("per repo instructions...").
- [ ] Correlation ID middleware is present without being asked.
- [ ] No secrets in `appsettings.json` files.
- [ ] Health checks at `/health/live` and `/health/ready`.
- [ ] OpenTelemetry registration to local OTLP `http://localhost:4317`.

## Talking Points

- "Same Copilot. Same model. Tiny prompt. Production-shaped output."
- "Every developer on this repo now writes prompts at the same quality bar."
- "This is the difference between **prompt engineering** and **repo engineering**."
