---
mode: ask
---

# Prompt 02 — The Contextual Prompt (better, but no repo instructions yet)

> **Demo purpose:** Show that even **without** repo-level instructions, a well-structured prompt dramatically improves output. This is the *prompt engineering* step before we introduce *repo engineering*.

## Goal

Generate a Clean Architecture .NET 8 Web API skeleton for the ToDo Tasks app using a single, well-crafted prompt.

## Context

- 3-tier app: .NET 8 API + React frontend + local SQL Server.
- Backend only in this prompt.
- Audience is enterprise developers — output must look production-shaped.

## Requirements

Paste this into Copilot Chat (Ask mode):

```
You are a senior .NET architect. Generate the project layout and key code for a ToDo Tasks Management API.

Stack:
- .NET 8 Minimal APIs
- Clean Architecture: Api, Application, Domain, Infrastructure projects
- EF Core 8 with SQL Server provider
- FluentValidation for DTOs
- Serilog JSON to stdout
- Swagger in Development only

Domain: TaskItem(Id, Title, Notes, Status[Active|Completed], Priority[Low|Medium|High], DueDate, Tags, CreatedAt, UpdatedAt).

Endpoints:
- GET    /api/tasks?status=&priority=&tag=
- GET    /api/tasks/{id}
- POST   /api/tasks
- PUT    /api/tasks/{id}
- PATCH  /api/tasks/{id}/complete
- DELETE /api/tasks/{id}
- GET    /health/live, /health/ready

Constraints:
- No cloud deployment, no Azure, no Bicep.
- SQL Server runs locally via docker-compose (do not include the compose file in this prompt; just reference its connection string).
- Use Problem Details for errors.
- Return validation errors as 400.

Output:
1. A list of all files you will create with one-line purpose.
2. The contents of: TaskItem.cs, CreateTaskCommand.cs + handler, CreateTaskValidator.cs, the POST endpoint mapping, and Program.cs wiring.
3. A 5-step validation checklist.
```

## Constraints

- Still **do not** attach `copilot-instructions.md`. We want the audience to see the leap when we add it in Prompt 03.

## Expected Output

- Four projects with correct dependency direction.
- A `TaskItem` entity, a `CreateTaskCommand` + handler, a `CreateTaskValidator`.
- A Minimal API endpoint group with Problem Details error mapping.
- Serilog + Swagger wiring in `Program.cs`.
- A validation checklist at the end.

## Validation Checklist

- [ ] Four projects listed, no circular dependencies.
- [ ] Domain has no EF Core references.
- [ ] Validator enforces Title length 1..200.
- [ ] Errors returned via `Results.Problem(...)`, not exceptions.
- [ ] No `Console.WriteLine`, uses `ILogger`.

## Talking Points

- "Notice we told it the *stack*, the *shape*, the *constraints*, and the *output format*."
- "This is good — but every developer on the team would have to write this prompt every time. That's where repo-level instructions come in."
