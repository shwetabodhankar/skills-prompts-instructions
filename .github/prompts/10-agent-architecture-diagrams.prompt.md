---
mode: agent
---

# Prompt 10 — Agent Mode: Generate Architecture Diagrams (Mermaid)

> **Demo purpose:** Show **Agent mode** reading the actual codebase and producing **fresh, accurate Mermaid diagrams** — not stale wiki pages. Architecture-as-code, regenerated on demand.

## Goal

Have Copilot scan the repo and produce `docs/architecture-generated.md` containing:

1. A **C4 context diagram** (system + external actors).
2. A **C4 container diagram** (web, API, DB, OTel collector).
3. A **component diagram** for the backend layers (Api → Application → Domain / Infrastructure).
4. A **sequence diagram** for `POST /api/tasks` showing middleware → endpoint → handler → repository → DB.
5. An **ERD** for the persistence model derived from `Domain/Tasks/*.cs` and `Infrastructure/Persistence/AppDbContext.cs`.

All diagrams use Mermaid fenced blocks.

## Pre-step

- Switch to **Agent mode**.
- The repo must contain backend source. If running on a clean workshop repo (no source yet), checkout `backup/after-prompt-07`.

## Requirements

Paste this:

```
Generate up-to-date architecture documentation for this repo by reading the source.

Steps:
1. Enumerate the solution: list every csproj under src/ and tests/, every package under web/src/features/, the docker-compose services, and any OTel wiring in Program.cs.
2. Read enough of Program.cs, AppDbContext, the Tasks endpoint group, and one handler to ground the diagrams in real code (do NOT invent symbols).
3. Produce docs/architecture-generated.md with these sections, in order, each preceded by a one-paragraph explanation:
   a. ## C4 — Context (mermaid C4Context or flowchart)
   b. ## C4 — Containers (mermaid flowchart LR)
   c. ## Backend Components (mermaid flowchart TD, layer boundaries)
   d. ## Sequence — POST /api/tasks (mermaid sequenceDiagram, include CorrelationIdMiddleware and FluentValidation filter)
   e. ## Persistence ERD (mermaid erDiagram derived from the actual TaskItem entity)
4. At the bottom, add a "Source of truth" section listing every file you read with its commit SHA (`git rev-parse HEAD:<file>`), so reviewers can verify the diagrams aren't drifting.
5. Validate every Mermaid block by feeding it through `mmdc` if available (`npx -y @mermaid-js/mermaid-cli -i - -o /dev/null`); if mmdc is unavailable, do a syntactic sanity-check yourself (matching brackets, recognized diagram keywords).
6. Print a short summary: how many diagrams, which files were read, which SHA they came from.

Do NOT modify docs/architecture.md — that is the hand-written overview. Write to docs/architecture-generated.md only.
```

## Constraints

- Every symbol in a diagram must trace back to a real file/type in the repo. No fabricated services.
- Mermaid only. No PNGs, no PlantUML.
- Do NOT add new dependencies (mmdc may be used via `npx -y`, not installed).
- The file is **regenerated** on each run — overwrite without asking.

## Expected Output

- `docs/architecture-generated.md` exists, ~5 Mermaid blocks, each prefaced by short prose.
- "Source of truth" section lists the input files + SHAs.
- Chat ends with a one-line summary.

## Validation Checklist

- [ ] File renders in VS Code's Markdown preview without Mermaid errors.
- [ ] Every container / component / entity in the diagrams is grep-able in the repo.
- [ ] The sequence diagram includes correlation ID flow (per `observability.instructions.md`).
- [ ] The ERD field types match `TaskItem.cs` exactly (Guid, string, enum, DateTimeOffset).
- [ ] Running the prompt again on the same SHA produces a file with the same SHA list.

## Talking Points

- "Wiki diagrams rot the moment they're written. Generated-on-demand diagrams *can't* drift — they're rebuilt from source."
- "Notice the SHA footer — every diagram is signed against the code it came from."
- "Wire this into a hook or CI step and your architecture page is always current."

## Example Output (excerpt)

````markdown
## Sequence — POST /api/tasks

```mermaid
sequenceDiagram
    participant C as Client
    participant CID as CorrelationIdMiddleware
    participant V as FluentValidation filter
    participant H as CreateTaskHandler
    participant R as TaskRepository
    participant DB as SQL Server
    C->>CID: POST /api/tasks (X-Correlation-ID?)
    CID->>V: scope opened, header echoed
    V-->>C: 400 ValidationProblem (if invalid)
    V->>H: CreateTaskCommand
    H->>R: AddAsync(entity, ct)
    R->>DB: INSERT TaskItems
    DB-->>R: rowcount=1
    R-->>H: TaskItem
    H-->>C: 201 Created + Location
```

### Source of truth
- `src/Api/Program.cs` @ a1b2c3d
- `src/Api/Middleware/CorrelationIdMiddleware.cs` @ a1b2c3d
- `src/Application/Tasks/UseCases/CreateTaskHandler.cs` @ a1b2c3d
````
