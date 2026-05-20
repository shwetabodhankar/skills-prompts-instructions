---
mode: edit
---

# Prompt 04 — Create the React Frontend

> **Demo purpose:** Show Copilot **Edit mode** working across multiple files in the `web/` workspace, guided by `frontend.instructions.md`.

## Goal

Scaffold the React 18 + Vite + TypeScript frontend with the Tasks feature (list, create, complete, delete, filter by status).

## Pre-step

- Switch Copilot to **Edit mode**.
- Add `.github/instructions/frontend.instructions.md` to the chat context.
- If `web/` already exists from a prior run, delete it (see runbook §Cleanup).

## Context

- API base URL: `http://localhost:5080`.
- Endpoints listed in `copilot-instructions.md` §4.
- Component structure per `frontend.instructions.md`.

## Requirements

Paste this into the Edit chat:

```
Create the React + Vite + TypeScript frontend in /web following the repo frontend instructions.

Scope:
- Vite + React 18 + TypeScript strict
- @tanstack/react-query for server state
- Zustand for the active filter (all/active/completed)
- A single Tasks feature with:
  - TaskList (renders tasks, filtered by Zustand store)
  - TaskListItem (title, priority badge, due date, complete button, delete button)
  - NewTaskForm (title required, optional notes, priority, due date, tags)
  - FilterBar (All / Active / Completed)
- shared/http.ts with a typed fetch wrapper that sends X-Correlation-ID
- zod schemas mirroring backend validation
- Vitest + React Testing Library set up in /web/src/test
- One smoke test for TaskList

Do NOT add styling frameworks beyond CSS Modules.
Do NOT add authentication.
```

## Expected Output

- `web/package.json`, `vite.config.ts`, `tsconfig.json` (strict).
- `web/src/app/main.tsx`, `App.tsx`, `providers.tsx` (QueryClientProvider).
- `web/src/features/tasks/` with `api/`, `components/`, `hooks/`, `taskStore.ts`, `types.ts`.
- `web/src/shared/http.ts` injecting `X-Correlation-ID`.
- `web/src/test/setup.ts` + MSW handlers.
- One passing smoke test.

## Validation Checklist

- [ ] `npm --prefix web install && npm --prefix web run build` succeeds.
- [ ] `npm --prefix web test` runs the smoke test and passes.
- [ ] No `any` types without a `// eslint-disable` justification.
- [ ] Every fetch sends `X-Correlation-ID`.
- [ ] Filter state lives in Zustand, server state in react-query.

## Talking Points

- "Edit mode applies changes across many files in one turn."
- "Frontend instructions kept us from inventing a state library we don't use."
