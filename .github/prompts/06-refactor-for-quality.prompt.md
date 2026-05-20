---
mode: edit
---

# Prompt 06 — Refactor for Quality

> **Demo purpose:** Show Copilot doing **targeted refactors** that respect the repo's standards — not random rewrites.

## Goal

Improve an existing handler (or a deliberately weak file from Prompt 01) by applying Clean Architecture, validation, and structured logging conventions.

## Pre-step

- Open the file(s) to refactor in the editor (e.g., `src/Api/Program.cs` or the messy file from Prompt 01).
- Switch to **Edit mode**.
- Attach `.github/instructions/backend.instructions.md` and `.github/instructions/observability.instructions.md`.

## Requirements

Paste this:

```
Refactor the open files to match repo conventions:

- Extract any inline business logic from Program.cs into Application use cases.
- Replace exceptions thrown across the API boundary with Problem Details responses.
- Convert any string-interpolated log calls to message templates with named properties.
- Add the correlation ID middleware if missing.
- Add FluentValidation for any DTO that lacks a validator.
- Do NOT change public route paths or response shapes — this is an internal refactor.
- Update / add tests so they still cover the refactored code paths.
```

## Constraints

- Behavior must be preserved (no API contract changes).
- No new dependencies unless strictly required.

## Expected Output

- Diffs across `Program.cs`, the affected handler, validator, middleware.
- Updated / new tests proving behavior preservation.
- Short summary of what changed and why.

## Validation Checklist

- [ ] `dotnet build` and `dotnet test` both pass.
- [ ] No `Console.WriteLine` or interpolated log strings remain.
- [ ] Endpoints still return the same status codes for the same inputs (verify with integration tests).
- [ ] Correlation ID header round-trips on every response.

## Talking Points

- "Notice Copilot didn't rewrite working code for fun — it touched only what the instructions demand."
- "Refactor prompts work best when the standard is written down once and applied many times."
