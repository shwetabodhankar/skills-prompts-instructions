# Skill — Review Code

## Purpose

Run a structured, repeatable code review on a diff or set of files, enforcing repo instructions and producing actionable findings — without rewriting files.

## When to Use

- Before opening a PR.
- Reviewing AI-generated changes (Prompt 07 output).
- Validating refactors (Prompt 06 output).

**Do not** use this skill to make changes. Pair it with `06-refactor-for-quality.prompt.md` if fixes are needed.

## Inputs Needed

1. **Diff** (staged changes, a PR URL, or explicit file list).
2. **Focus areas** (default: security → architecture → observability → tests → style).

## Steps

1. Enumerate changed files. For each, identify the layer (Domain/Application/Infrastructure/Api/Web/Tests).
2. For each file, walk the focus areas:
   - **Security:** input validation, secret leakage, SQL injection, CORS, headers, auth.
   - **Architecture:** layer boundaries (no EF Core in Domain, no HTTP in Application), DI shape, no circular refs.
   - **Observability:** message-template logs, correlation ID propagation, spans on new handlers.
   - **Tests:** behavior coverage, no flake patterns, no class-name selectors, no snapshot bloat.
   - **Style:** naming, nullable, async hygiene, TS strictness.
3. Record every finding as: **severity | file | line | issue | suggested fix | rule cited**.
4. Sort findings: `blocker` → `major` → `minor` → `nit`.
5. Produce a verdict:
   - **request-changes** if any `blocker`.
   - **approve-with-comments** if `major` or `minor` only.
   - **approve** if `nit` only or none.
6. Output a one-paragraph summary explaining the verdict.

## Output Expectations

- A markdown findings table.
- A verdict line + short paragraph.
- No file edits.
- Every finding cites a specific rule (e.g., "security.instructions.md §Logging", "backend.instructions.md §Persistence").

## Validation Checklist

- [ ] Every changed file appears in the findings table at least once (or is explicitly marked "no findings").
- [ ] Every blocker has a concrete suggested fix.
- [ ] Verdict matches severity distribution.
- [ ] No invented file paths or line numbers — only those present in the diff.

## Example Invocation

```
Apply the review-code skill to the currently staged diff. Focus on security and observability first; minor style nits last.
```
