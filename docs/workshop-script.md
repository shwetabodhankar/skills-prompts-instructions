# Workshop Script — 60 Minutes

> **Title:** *From Prompting to Agentic Engineering: Building a 3-Tier ToDo Tasks App with GitHub Copilot*
> **Audience:** Enterprise developers, tech leads, architects.
> **Outcome:** Attendees leave knowing the difference between prompting, repo engineering, and agentic workflows — and have a template repo to copy.

---

## Agenda (60 minutes)

| Time | Segment | Mode |
|---|---|---|
| 0:00 – 0:05 | Opening + the maturity model pitch | Slides |
| 0:05 – 0:10 | Demo 1 — Bad prompt (Prompt 01) | Ask |
| 0:10 – 0:18 | Demo 2 — Contextual prompt (Prompt 02) | Ask |
| 0:18 – 0:28 | Demo 3 — Repo instructions (Prompt 03) | Ask |
| 0:28 – 0:36 | Demo 4 — React frontend via Edit mode (Prompt 04) | Edit |
| 0:36 – 0:44 | Demo 5 — Tests via skill (Prompt 05) | Edit |
| 0:44 – 0:54 | Demo 6 — Agent mode, end-to-end feature (Prompt 07) | Agent |
| 0:54 – 0:58 | Demo 7 — Code review (Prompt 08) | Ask |
| 0:58 – 1:00 | Wrap, takeaways, repo link | Slides |

> Demo 6 (refactor, Prompt 06) is an **on-deck spare**. If Demo 4 or 5 ran long, skip refactor and go straight to Agent mode.

---

## 0:00 – 0:05 — Opening

**Say:**

> "Most teams use Copilot like a fancier autocomplete. Today we're going to walk the same Copilot through five maturity stages on one project — a ToDo Tasks app — and you'll see the output go from 'unmergeable' to 'ship it'. Same model. Same tool. Different engineering practice."

Show one slide: the maturity ladder.
1. Prompting → 2. Contextual prompting → 3. Repo instructions → 4. Skills → 5. Agent mode.

---

## 0:05 – 0:10 — Demo 1: The Bad Prompt

**Before demo, say:**

> "Let's start where everyone starts. A dev opens Copilot Chat and types what they're thinking."

**Open:** new Copilot Chat (Ask mode), **no files attached**, **instructions disabled or empty workspace**.

**Copy-paste:**
```
make me a todo app in dotnet
```

**What success looks like:** Copilot returns a one-file in-memory app, no tests, no DB, no validation, possibly a wrong .NET version.

**Talking points (~60 sec):**
- "No project layout. No persistence. Nothing we'd put through a PR."
- "And tomorrow morning, every dev on the team writes the same kind of prompt and gets the same kind of output."

**Backup plan:** If Copilot produces something unusually good, point out 3 missing things: tests, persistence, validation. The asymmetry still lands.

---

## 0:10 – 0:18 — Demo 2: The Contextual Prompt

**Before demo, say:**

> "Same model, same chat. This time I'm going to think like an architect for 60 seconds before I type."

**Open:** `.github/prompts/02-good-backend.prompt.md`. Copy its prompt body into Ask mode.

**What success looks like:** Four projects, Clean Architecture, FluentValidation, Serilog, Swagger, validation checklist at the end.

**Talking points:**
- "Look at the difference. Same Copilot."
- "But — I had to write a 30-line prompt. Every dev. Every time. That doesn't scale."
- "What if the prompt could *live in the repo*?"

**Before/After:** Pull up both outputs side-by-side. Count the missing concerns in Demo 1 (no DB, no tests, no logging, no layering).

**Backup plan:** If output drifts (wrong package versions, missing project), highlight the drift — then use it as the lead-in to Demo 3 ("notice the drift — instructions fix this").

---

## 0:18 – 0:28 — Demo 3: Repo-Level Instructions

**Before demo, say:**

> "Now I'm going to show you the move that changes how your whole team uses Copilot. We don't write longer prompts. We write the rules **once**, in the repo."

**Open in order (15 seconds each):**
1. `.github/copilot-instructions.md` — scroll through sections 2, 10, 11.
2. `.github/instructions/backend.instructions.md` — point out the `applyTo` glob.

**Then open** `.github/prompts/03-add-instructions.prompt.md` and copy its **tiny** prompt body into Ask mode.

**What success looks like:**
- Output matches Demo 2 in quality.
- Prompt is ~5 lines.
- Output includes correlation ID middleware and OpenTelemetry **without being asked**.

**Talking points:**
- "The prompt shrank. The output got *better*."
- "This is the move: stop writing long prompts, start writing repo instructions."
- "Every dev on this repo now writes prompts at the same quality bar — even the new hire on day one."

**Before/After:** Side-by-side prompt length (Demo 2 vs. Demo 3) — same output quality.

**Backup plan:** If correlation ID middleware doesn't appear, explicitly say "ask Copilot what it skipped" — that's also a great moment.

---

## 0:28 – 0:36 — Demo 4: React Frontend via Edit Mode

**Before demo, say:**

> "So far we've been in Ask mode — Copilot talks. Now let's switch to Edit mode — Copilot writes across many files at once. And we'll lean on `frontend.instructions.md` for the standards."

**Open:** `.github/prompts/04-create-react-frontend.prompt.md`.

**Switch:** Edit mode. Attach `.github/instructions/frontend.instructions.md`.

**Copy-paste** the prompt body.

**What success looks like:** Vite project, strict TS, react-query + Zustand, MSW, one passing smoke test.

**Talking points:**
- "Notice the feature-folder layout matches the instructions exactly."
- "It picked react-query for server state and Zustand for filter state — because that's the rule."

**Backup plan:** If Vite scaffolding fails (network glitch), have a pre-baked `web/` branch ready (`git checkout web-prebuilt`). Show the diff instead of running the install.

---

## 0:36 – 0:44 — Demo 5: Tests via Skill

**Before demo, say:**

> "Instructions tell Copilot *what* to do. Skills tell Copilot *how* to do specific recurring jobs. Like generating tests."

**Open:** `.github/skills/generate-tests.skill.md` — scroll once.

**Open:** `.github/prompts/05-generate-tests.prompt.md` — copy prompt body.

**Switch:** Edit mode. Attach `.github/instructions/testing.instructions.md` and `.github/skills/generate-tests.skill.md`.

**What success looks like:** Tests across handler, integration, frontend, Playwright. All passing.

**Talking points:**
- "Skills are how you bottle expertise: 'this is how *we* test.'"
- "Every test follows the same AAA pattern, no class-name selectors, no `Thread.Sleep`."

**Backup plan:** Run only `dotnet test` on backend tests live (fast); skip running frontend tests if time is tight. Mention they pass locally.

---

## 0:44 – 0:54 — Demo 6: Agent Mode End-to-End

**Before demo, say:**

> "Now the headline. We're going to give Copilot a feature that touches backend, frontend, DB, and tests — and let it drive the keyboard, the terminal, and the test runner."

**Pre-flight:**
- `docker compose up -d` already running.
- `dotnet build` is green.
- All previous demo files saved & committed (so the agent operates on a clean baseline).

**Switch:** Agent mode.

**Open:** `.github/prompts/07-agent-mode-end-to-end.prompt.md`. Copy prompt body.

**What success looks like:** The agent plans, edits across both stacks, runs builds and tests, fixes failures, and reports. New endpoint reachable, new button visible only when overdue tasks exist.

**Talking points (while it works):**
- "Watch the loop: edit → build → test → fix. That's the agentic loop."
- "Your job shifted from typing to reviewing."
- "And every decision the agent makes is anchored to the instructions and skills we already wrote."

**Backup plan:** This is the demo most likely to wobble. Two safety nets:
1. Keep a recorded 90-second screen capture of a successful agent run; cut to it if the live one stalls past 4 minutes.
2. Have a `git stash` of the expected final diff; if needed, `git stash pop` and say "here's the diff it landed on — let's walk it."

---

## 0:54 – 0:58 — Demo 7: Code Review

**Before demo, say:**

> "Last move. The agent wrote a feature. Who reviews it? Let's use Copilot — guided by the same instructions — to grade itself."

**Switch:** Ask mode. Stage the diff: `git add -A`.

**Open:** `.github/prompts/08-code-review.prompt.md`. Copy prompt body.

**What success looks like:** A findings table with at least one minor or nit, a verdict, no rewrites.

**Talking points:**
- "Same rules generated it, same rules reviewed it. Closed loop."
- "Reviewers spend their time on architecture and intent, not on style nits."

---

## 0:58 – 1:00 — Wrap

**Say:**

> "Five stages: prompt → contextual prompt → repo instructions → skills → agent mode. The repo we built today is the template. Fork it, adapt the instructions to your stack, and your team starts at level 3 on day one. Questions?"

Drop the repo URL. End.

---

## Before/After Talking Points (cheat sheet)

| Stage | Before | After |
|---|---|---|
| Prompt 01 → 02 | 1-line prompt, 1-file output | 30-line prompt, layered solution |
| Prompt 02 → 03 | Long prompt every time | 5-line prompt, same quality, *team-wide* |
| Edit mode | Ask mode requires copy-pasting code | Multi-file edits in one turn |
| Skills | "Generate tests" is a coin flip | Tests follow house style every time |
| Agent | Human drives build/test loop | Copilot drives loop, human reviews |
| Review | Manual nitpicking | Rule-anchored findings table |

---

## Universal Backup Plan

If **anything** fails live:
1. Don't apologize twice. Say "let's look at what should have happened" and show the pre-baked output from `docs/before-after-examples.md`.
2. Make the lesson the headline: "this is *also* the point — your repo instructions should be testable in CI so output drift is caught before demo day."
3. Move on. The maturity ladder still lands without every demo being perfect.
