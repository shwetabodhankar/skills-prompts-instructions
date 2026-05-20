---
mode: ask
---

# Prompt 01 — The "Bad" Prompt (intentionally weak)

> **Demo purpose:** Show what happens when developers prompt Copilot with vague, contextless requests. This is the *before* picture. **Do not improve this prompt** — its weakness is the point.

## Goal

Demonstrate low-quality Copilot output produced by an under-specified prompt.

## Context

None provided on purpose.

## Requirements

Copy-paste the following into Copilot Chat (Ask mode):

```
make me a todo app in dotnet
```

## Constraints

- Do NOT open `copilot-instructions.md`.
- Do NOT attach any files.
- Do NOT specify .NET version, project structure, database, or testing.

## Expected Output (what Copilot will likely do)

- A single-file Program.cs with an in-memory list.
- No persistence, no validation, no tests, no logging.
- Possibly a different .NET version than the team standard.
- No project structure, no DI, no Swagger.

## Validation Checklist (for the speaker, not Copilot)

- [ ] Output is in a single file or two files at most.
- [ ] No layering, no tests, no SQL Server.
- [ ] Audience can immediately spot 5+ problems.
- [ ] Speaker can use this as a foil for prompt 02.

## Talking Points

- "This is what most teams do on day one."
- "Copilot is only as good as what you tell it."
- "Watch how the next prompt — same model, same Copilot — produces something we'd actually merge."
