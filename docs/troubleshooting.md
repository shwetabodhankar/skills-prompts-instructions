# Troubleshooting

Common issues encountered during the workshop and how to recover quickly.

## Copilot

### "I can't help with that" / empty response
- Close and reopen the chat panel.
- Switch mode (Ask ↔ Edit) and back.
- Confirm the file isn't in a folder excluded by `github.copilot.exclude`.

### Instructions aren't being applied
- Check `"github.copilot.chat.useInstructionFiles": true` in user/workspace settings.
- Confirm the file is under `.github/` (or wherever Copilot expects for your VS Code version).
- For `instructions/*.instructions.md`, verify the `applyTo` frontmatter matches the open file's path.
- Restart VS Code if instructions were just added.

### Output drifts from repo standards
- The relevant instruction file might not be **attached** to the chat. Attach it explicitly.
- Make the prompt say: "Follow the repo conventions in `.github/copilot-instructions.md`."

### Agent stalls or loops
- Stop the agent.
- Reduce scope: ask it to do one layer at a time (backend, then frontend).
- Make sure the working tree is clean (`git status`) so it isn't fighting unrelated changes.

---

## .NET / Backend

### `dotnet` not found
- Install .NET 8 SDK from https://dotnet.microsoft.com/download/dotnet/8.0.
- Restart the terminal so `PATH` updates.

### EF Core migration fails on startup
- DB not up: `docker compose up -d` and wait ~15 seconds.
- Wrong password: ensure `.env` matches the value referenced in `appsettings.Development.json`.

### Port 5080 already in use
- Find the offender: `Get-NetTCPConnection -LocalPort 5080` (PowerShell) or `lsof -i :5080` (mac/linux).
- Change `launchSettings.json` `applicationUrl` to `http://localhost:5081` and update `web/.env.development`.

### Serilog logs are empty
- Check `Serilog` section in `appsettings.Development.json` includes `"Console"` sink.
- Confirm `Log.Logger` is configured **before** `WebApplication.CreateBuilder` — or use `UseSerilog((ctx,cfg)=>...)`.

### OpenTelemetry exporter errors flood the console
- Either start a local collector (e.g., `docker run -p 4317:4317 otel/opentelemetry-collector`), or remove the `AddOtlpExporter(...)` line for the demo.
- Exporter failures are warnings, not crashes — safe to ignore for the demo if narrated.

---

## React / Frontend

### `npm install` is slow or fails
- Use `npm ci` if `package-lock.json` exists.
- Clear cache: `npm cache clean --force`, then retry.
- Fall back to the `backup/after-prompt-04` branch.

### CORS errors in browser console
- API CORS allows only `http://localhost:5173` in Development.
- If you changed the Vite port, update the CORS policy in `Program.cs`.

### react-query keys mismatch
- All query keys must come from `features/tasks/api/keys.ts`. Search for inline `['tasks']` literals and replace.

### Vitest can't find tests
- Confirm `vite.config.ts` has `test: { environment: 'jsdom', setupFiles: ['./src/test/setup.ts'], globals: true }`.

### Playwright browsers missing
- Run `npx playwright install`.
- For the E2E spec, ensure both API and Vite are running (or use the `webServer` config in `playwright.config.ts`).

---

## Docker / SQL Server

### Container exits immediately
- Password too weak. `SA_PASSWORD` must be 8+ chars with upper, lower, digit, symbol.
- Architecture mismatch on Apple Silicon: add `platform: linux/amd64` to the `mssql` service or use Azure SQL Edge.

### "Login failed for user 'sa'"
- Container started before `SA_PASSWORD` was set. Recreate: `docker compose down -v && docker compose up -d`.

### Cannot connect from the API
- Connection string must use `Server=localhost,1433` (not `host.docker.internal` when running the API on the host).
- `TrustServerCertificate=True` is required for the dev cert.

---

## Tests

### Integration tests fail with "database does not exist"
- Tests need migrations applied. Either run `dotnet ef database update --project src/Infrastructure --startup-project src/Api` or have the integration fixture call `Database.Migrate()` in setup.

### Tests are flaky
- Search for `Thread.Sleep`, `waitForTimeout`, hard-coded delays — replace with awaited assertions / `findBy*`.
- Confirm tests don't share mutable state via static fields.

### Coverage low on Application
- Likely missing the failure-path tests. Use `skills/generate-tests.skill.md` and ask explicitly for failure scenarios.

---

## Live Demo Recovery

| Symptom | Quick recovery |
|---|---|
| Copilot output incomplete or wrong | Show the matching section in `docs/before-after-examples.md`. Make the lesson the headline. |
| Build/test red and unfixable in 60 sec | `git checkout backup/after-prompt-NN`. Walk the diff. |
| Network down | Cut to recorded screen capture. Narrate as if live. |
| Audience question derails timing | "Great question — let me park that for the wrap." Move on. |

The workshop lands even if 1–2 demos partially fail. The narrative — *prompting → repo engineering → agentic* — is the deliverable.
