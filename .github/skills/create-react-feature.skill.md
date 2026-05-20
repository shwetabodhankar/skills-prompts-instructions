# Skill — Create React Feature

## Purpose

Add a new feature folder under `web/src/features/` that follows `frontend.instructions.md` exactly — including components, server-state hooks, optional Zustand store, zod schemas, and tests.

## When to Use

- Adding a new bounded UI capability (e.g., "Comments", "Reminders").
- Splitting an oversized feature folder.

**Do not** use this skill for one-off shared primitives — those belong in `web/src/shared/ui/`.

## Inputs Needed

1. **Feature name** (kebab → folder name; PascalCase for components).
2. **Backend endpoints** the feature consumes (method + path + DTOs).
3. **UI surfaces** (list, form, detail, etc.) and which page hosts them.
4. **Cross-cutting UI state** to persist in Zustand, if any.

## Steps

1. Create `web/src/features/<name>/` with:
   - `api/<name>Api.ts` — react-query `useQuery` / `useMutation` hooks.
   - `components/` — one file per component, plus co-located tests.
   - `hooks/` — domain-specific hooks (e.g., `useCompleteTask`).
   - `types.ts` — TS types mirroring backend DTOs.
   - `schemas.ts` — zod schemas mirroring backend validation.
   - `<name>Store.ts` — Zustand store only if cross-cutting UI state exists.
2. Wire components into the host page in `app/`.
3. Register react-query keys in a single `keys.ts` exported object — never inline string keys.
4. Add MSW handlers in `src/test/handlers.ts` for every new endpoint.
5. Generate at least one Vitest test per component with logic (skip pure presentational ones).
6. Ensure all HTTP calls go through `shared/http.ts`.
7. Run `npm --prefix web test` and `npm --prefix web run build` to verify.

## Output Expectations

- New feature folder matches the canonical layout.
- No `any`, no inline fetch, no `useEffect(fetch)`.
- All forms use `react-hook-form` + `zodResolver`.
- Accessible: every input has a label, every button has a name.

## Validation Checklist

- [ ] `npm --prefix web run build` passes.
- [ ] `npm --prefix web test` passes.
- [ ] `npm --prefix web run lint` passes with zero new warnings.
- [ ] Manual smoke: feature appears on the host page, mutations invalidate the correct query keys.

## Example Invocation

```
Apply the create-react-feature skill.

Feature: comments
Endpoints:
- GET    /api/tasks/{id}/comments
- POST   /api/tasks/{id}/comments  body { body: string }
UI: a CommentsPanel rendered inside TaskDetail.
No cross-cutting UI state needed.
```
