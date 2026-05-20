---
mode: ask
---

# Prompt 08 — Code Review

> **Demo purpose:** Show Copilot acting as a reviewer that enforces the same standards developers wrote into the repo — closing the loop.

## Goal

Run a structured review on the changes produced by Prompt 07 (or on a PR diff).

## Pre-step

- Stage the changes from Prompt 07 (do not commit yet): `git add -A`.
- Attach `.github/skills/review-code.skill.md` and `.github/instructions/security.instructions.md`.

## Requirements

Paste this:

```
Apply the review-code skill against the currently staged diff.

Focus areas in order:
1. Security: input validation, SQL injection, secret leakage, CORS, headers.
2. Architecture: layer boundaries, dependency direction, no I/O in Domain.
3. Observability: structured logging templates, correlation ID propagation, OTLP spans on new handlers.
4. Tests: coverage of new behavior, no flaky waits, no class-name selectors.
5. Style: naming, nullable annotations, async hygiene.

Output:
- A table of findings: severity (blocker/major/minor/nit) | file | line | issue | suggested fix.
- A 1-paragraph overall verdict: approve / approve-with-comments / request-changes.
Do NOT rewrite files in this prompt — Ask mode only.
```

## Expected Output

- A findings table (markdown).
- A verdict paragraph.
- No file edits.

## Validation Checklist

- [ ] Every finding cites a file + line.
- [ ] Every finding references a specific instruction or skill rule.
- [ ] Findings are sorted by severity.
- [ ] Verdict matches the severity distribution (no "approve" if blockers exist).

## Talking Points

- "The review uses the same rules the generation used — same source of truth."
- "This is how you scale code review across a team without manual nitpicking."
