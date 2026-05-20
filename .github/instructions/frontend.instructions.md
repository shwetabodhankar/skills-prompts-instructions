---
applyTo: "web/**/*.{ts,tsx}"
---

# Frontend Instructions (React 18 + Vite + TypeScript)

These rules apply automatically whenever a TS/TSX file under `web/` is in context.

## Folder Layout

```
web/src/
  app/              # main.tsx, App.tsx, providers.tsx, routes.tsx
  features/tasks/
    api/            # tasksApi.ts (react-query hooks)
    components/     # TaskList.tsx, NewTaskForm.tsx, FilterBar.tsx, ...
    hooks/          # useCompleteTask.ts, ...
    taskStore.ts    # Zustand (filter only)
    types.ts        # TaskItem, TaskStatus, Priority
    schemas.ts      # zod schemas
  shared/
    http.ts         # fetch wrapper, X-Correlation-ID injection
    ui/             # Button, Badge, Field — generic primitives
  test/
    setup.ts        # vitest globals, MSW server start
    handlers.ts     # MSW request handlers
```

## Component Rules

- Function components + hooks only.
- One default export per file; same name as the file.
- Co-locate `Component.tsx` with `Component.test.tsx`.
- Props are typed as a named `interface` ending in `Props`.

## State

- **Local first:** `useState` / `useReducer` inside the component.
- **Cross-cutting UI state:** Zustand store in `features/<feature>/<feature>Store.ts`.
- **Server state:** `@tanstack/react-query` only. No `useEffect(fetch)`.

## Data Fetching

- All HTTP goes through `shared/http.ts`.
- The wrapper:
  - Prefixes `import.meta.env.VITE_API_BASE_URL` (defaults to `http://localhost:5080`).
  - Generates a `X-Correlation-ID` per request (`crypto.randomUUID()`).
  - Throws a typed `HttpError` on non-2xx, exposing `status` + parsed Problem Details body.

## Validation

- `zod` schemas in `features/<feature>/schemas.ts` mirror backend constraints (e.g., title 1..200).
- Forms use `react-hook-form` + `zodResolver`.

## Styling

- CSS Modules (`Component.module.css`). No global stylesheets except `app/index.css` (resets + tokens).
- No Tailwind unless added to repo conventions later.

## Accessibility

- Every interactive element has an accessible name.
- Tests query by `getByRole`, `getByLabelText`, `getByText` — **never** by class or `data-testid` unless no semantic query exists.

## TypeScript

- `"strict": true`, `"noUncheckedIndexedAccess": true`.
- No `any`. If unavoidable, add `// eslint-disable-next-line @typescript-eslint/no-explicit-any` with a one-line reason.

## Forbidden

- `useEffect` for data fetching.
- Inline fetch calls (must go through `shared/http.ts`).
- Importing from `features/X` into `features/Y` — go through `shared/` or lift to `app/`.
