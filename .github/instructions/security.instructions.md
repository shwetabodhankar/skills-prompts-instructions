---
applyTo: "**"
---

# Security Instructions

These rules apply to all code in the repository. Copilot must refuse to generate code that violates them.

## Input Validation

- Every inbound DTO has a FluentValidation validator (backend) and a zod schema (frontend).
- Validate at the boundary; trust your own domain objects afterwards.
- Numeric and string lengths are bounded — never accept unbounded input.

## Persistence

- EF Core only. No raw `FormattableString` SQL with user input concatenated.
- Bulk operations use `ExecuteUpdateAsync` / `ExecuteDeleteAsync` (still parameterized).

## Secrets

- **No** secrets in source files (`.cs`, `.ts`, `.json` committed to git).
- Local SQL Server password lives in `.env` (gitignored). `.env.example` ships a placeholder.
- For per-developer secrets, use `dotnet user-secrets`.

## Transport & Headers

- Backend middleware sets:
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: no-referrer`
  - `Content-Security-Policy: default-src 'none'` (API responses are JSON only)
  - `X-Frame-Options: DENY`
- CORS: in `Development`, allow `http://localhost:5173` and `http://localhost:5080`. In any other environment, deny.

## Error Surface

- Never include stack traces, SQL text, or internal exception messages in HTTP responses.
- Use Problem Details (`application/problem+json`) with a stable `type` URI and a `traceId` that matches the correlation ID.

## Logging

- Never log secrets, full request bodies for write endpoints, or PII beyond user-supplied task content (which is the product itself).
- Redact connection strings if they ever appear in startup logs.

## Frontend

- No `dangerouslySetInnerHTML`.
- All user-rendered strings flow through React's default escaping.
- Tokens (if/when added) are stored in memory, not `localStorage`.

## Dependencies

- Pin versions in `package.json` and `*.csproj`. No floating `^` or `*` on critical packages (EF Core, ASP.NET, react, vite).
- New runtime dependencies require justification — call it out in the PR / chat.

## When Generating Code

If a request would violate any rule above, Copilot must:
1. Stop.
2. Cite the rule.
3. Offer a compliant alternative.
