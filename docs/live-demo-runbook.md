# Live Demo Runbook

The exact, do-this-in-this-order sequence for running the workshop live.

## Pre-flight (15 minutes before stage)

1. **Hardware/network**
   - Plug in power. Disable sleep.
   - Wired ethernet preferred; backup hotspot tested.
   - Display resolution: 1920×1080 to keep code readable.
2. **Tooling**
   - VS Code latest, GitHub Copilot extension signed in, Agent mode enabled in settings.
   - Docker Desktop running.
   - `.NET 8 SDK`, `Node 20+`, `pnpm` or `npm`, `Playwright` browsers installed (`npx playwright install`).
3. **Repo state**
   ```bash
   git checkout main
   git pull
   git clean -fdx -e .env
   docker compose up -d
   ```
4. **Pre-baked branches** (safety nets — see Cleanup section to create them):
   - `backup/after-prompt-02` — Demo 2 output committed.
   - `backup/after-prompt-03` — Demo 3 output committed.
   - `backup/after-prompt-04` — web frontend scaffolded.
   - `backup/after-prompt-07` — agent feature complete.
5. **Browser tabs**
   - `http://localhost:5080/swagger`
   - `http://localhost:5173`
   - The repo on github.com
6. **Copilot Chat panels** — open and pinned: Ask, Edit, Agent.
7. Close email, Slack, notifications. Toggle Do Not Disturb.

---

## Demo Sequence

### Demo 1 — Bad Prompt
- **Prompt file:** `.github/prompts/01-bad-backend.prompt.md`
- **Copilot mode:** Ask
- **Context:** none — temporarily disable instructions (`"github.copilot.chat.useInstructionFiles": false` in user settings) OR open a scratch workspace.
- **Action:** Paste the one-liner from the prompt file.
- **Inspect:** point at what's missing — DB, tests, validation, layering.
- **Time budget:** 4 min.

### Demo 2 — Contextual Prompt
- **Prompt file:** `.github/prompts/02-good-backend.prompt.md`
- **Copilot mode:** Ask
- **Context:** still no repo instructions (keep them disabled).
- **Action:** Paste the prompt body.
- **Inspect:** four projects, validator, Serilog wiring, error mapping.
- **Time budget:** 7 min.

### Demo 3 — Repo Instructions
- **Re-enable instructions:** set `"github.copilot.chat.useInstructionFiles": true`.
- Open and quickly scroll `.github/copilot-instructions.md` and `.github/instructions/backend.instructions.md`.
- **Prompt file:** `.github/prompts/03-add-instructions.prompt.md`
- **Copilot mode:** Ask
- **Action:** Paste the short prompt body.
- **Inspect:** correlation ID middleware, OpenTelemetry wiring, health checks — all appearing without being asked.
- **Time budget:** 9 min.

### Demo 4 — React Frontend (Edit Mode)
- **Prompt file:** `.github/prompts/04-create-react-frontend.prompt.md`
- **Copilot mode:** Edit
- **Pre-step:** ensure `web/` does not exist. If it does:
  ```bash
  rm -rf web
  ```
- **Action:** attach `frontend.instructions.md`, paste prompt body, approve file creations.
- **Inspect:** `web/src/features/tasks/` layout, `shared/http.ts` correlation ID injection, MSW handlers, one passing smoke test.
- **Verify:**
  ```bash
  npm --prefix web install
  npm --prefix web test
  ```
- **Time budget:** 8 min. If install is slow, switch to `backup/after-prompt-04`.

### Demo 5 — Tests
- **Prompt file:** `.github/prompts/05-generate-tests.prompt.md`
- **Copilot mode:** Edit
- **Pre-step:** attach `testing.instructions.md` and `skills/generate-tests.skill.md`.
- **Action:** paste prompt body.
- **Inspect:** AAA layout, FluentAssertions, no `Thread.Sleep`, MSW usage in React tests.
- **Verify (pick one to run live):**
  ```bash
  dotnet test --filter "FullyQualifiedName~Application.Tests"
  ```
- **Time budget:** 8 min.

### Demo 6 (optional) — Refactor for Quality
- Only run if Demos 4–5 finished early.
- **Prompt file:** `.github/prompts/06-refactor-for-quality.prompt.md`
- **Copilot mode:** Edit
- **Action:** open a messy file (e.g., the output of Demo 1 saved as `scratch/Program.cs`). Paste prompt body.
- **Inspect:** logging cleanup, validator addition, Problem Details mapping.

### Demo 7 — Agent Mode End-to-End
- **Prompt file:** `.github/prompts/07-agent-mode-end-to-end.prompt.md`
- **Copilot mode:** Agent
- **Pre-step:** `docker compose ps` shows SQL Server up. `dotnet build` is green.
- **Action:** paste prompt body. Approve tool calls as they appear.
- **Inspect:** plan announcement, file edits across both stacks, build/test runs.
- **Verify:** the agent reports green tests. Manually `curl -X POST http://localhost:5080/api/tasks/bulk-complete-overdue` to show it works.
- **Time budget:** 10 min. Hard stop at 12; if not done, cut to `backup/after-prompt-07` and walk the diff.

### Demo 8 — Code Review
- **Prompt file:** `.github/prompts/08-code-review.prompt.md`
- **Copilot mode:** Ask
- **Pre-step:** `git add -A` to stage Demo 7's changes.
- **Action:** attach `skills/review-code.skill.md` and `instructions/security.instructions.md`. Paste prompt body.
- **Inspect:** findings table, verdict, no file edits.
- **Time budget:** 4 min.

---

## Explaining Each Improvement (one-liners)

| Demo | One-liner |
|---|---|
| 1 → 2 | "Same Copilot, ten times the context — ten times the value." |
| 2 → 3 | "We moved the context out of the prompt and into the repo. Now the whole team gets it for free." |
| 3 → 4 | "Edit mode is for multi-file work — Ask is for thinking together." |
| 4 → 5 | "Skills are bottled expertise. Tests now follow the same recipe every time." |
| 5 → 7 | "Agent mode closes the loop: edit, build, test, fix — without us." |
| 7 → 8 | "The same rules that generate code can grade it. Reviewers focus on intent." |

---

## Cleanup / Reset Between Runs

Between practice runs **or** before a fresh demo session:

```bash
# Drop generated source
git checkout main
git clean -fdx -e .env -e backup/

# Recreate baseline branches if needed
# (run once after a clean Demo 2 / 3 / 4 / 7)
git checkout -b backup/after-prompt-02
git add -A && git commit -m "baseline: after prompt 02"
git push origin backup/after-prompt-02
git checkout main

# Reset DB
docker compose down -v
docker compose up -d
```

**Do NOT delete `.env`** — that's the demo SQL Server password.

**Do NOT push** demo branches to a shared remote during the talk; commit locally only, push after.

---

## Failure Modes & Mitigations

| Symptom | Mitigation |
|---|---|
| Copilot returns "I can't help with that" | Re-open chat panel, retry. If persistent, switch to Ask mode and continue narrating from `before-after-examples.md`. |
| `dotnet build` fails on first generation | Often a missing `using`. Either fix live (good teaching moment) or accept Copilot's first fix offer. |
| `docker compose` port conflict | Edit `docker-compose.yml` to map `1434:1433`, update connection string. |
| Agent stalls > 4 min | Stop it. Switch to `backup/after-prompt-07`. Walk the diff. |
| Vite install slow | Switch to `backup/after-prompt-04`. |
| Network down entirely | Cut to recorded screen capture of Demo 7. Narrate. |
