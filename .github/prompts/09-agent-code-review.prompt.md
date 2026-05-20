---
mode: agent
---

# Prompt 09 — Agent Mode: Automated Code Review on a PR Branch

> **Demo purpose:** Show **Agent mode** acting as a reviewer that drives `git`, runs builds and tests, applies the `review-code` skill, and writes its findings to a markdown file the team can attach to a PR.

This is the *agent-driven* counterpart to Prompt 08 (which is Ask-mode review only). Use it when the goal is a repeatable, scriptable review — not a chat conversation.

## Goal

Have Copilot:
1. Inspect the current branch's diff against `main`.
2. Build the solution and run the test suites it touches.
3. Apply the `review-code` skill against the diff.
4. Write a structured `REVIEW.md` to the repo root.
5. Report the verdict and exit.

## Pre-step

- Switch to **Agent mode**.
- Be on a feature branch with uncommitted or unmerged work (e.g., the output of Prompt 07).
- Attach `.github/skills/review-code.skill.md`, `.github/instructions/security.instructions.md`, `.github/instructions/observability.instructions.md`.

## Requirements

Paste this:

```
Act as an automated code reviewer for the current branch.

Steps:
1. Run `git fetch origin main` and `git diff --stat origin/main...HEAD` to enumerate changed files. If no changes vs main, stop and say so.
2. For each changed C# project, run `dotnet build` and `dotnet test --filter "FullyQualifiedName~<project>"`. Capture pass/fail counts.
3. For each changed TS/TSX file under web/, run `npm --prefix web run lint` and the targeted `npm --prefix web test -- <pattern>`.
4. Apply the review-code skill against the diff. Anchor every finding to a specific instruction or skill rule.
5. Write the result to `REVIEW.md` at the repo root with this structure:
   - Summary table (files changed, tests run, tests passed, blockers, majors, minors, nits).
   - Findings table: severity | file | line | issue | suggested fix | rule.
   - Verdict paragraph (approve / approve-with-comments / request-changes).
   - Reproduction commands the reviewer can copy-paste.
6. Print the verdict line to chat and stop. Do NOT commit REVIEW.md — leave it untracked for the human to inspect.
```

## Constraints

- The agent must NOT auto-fix issues in this prompt — review only.
- The agent must NOT commit or push.
- The agent must NOT delete files outside its own working scope.

## Expected Output

- `REVIEW.md` exists at the repo root with the structure above.
- Chat ends with one line like: `Verdict: approve-with-comments (0 blockers, 1 major, 2 minors).`
- Tests were actually run — the summary table shows real counts, not placeholders.

## Validation Checklist

- [ ] `REVIEW.md` exists and is well-formed markdown.
- [ ] Every finding cites a file + line that exists in the diff.
- [ ] Every finding cites a specific rule from instructions or skills.
- [ ] Verdict matches the severity distribution (no "approve" if a blocker exists).
- [ ] No production files were modified.

## Talking Points

- "Agent mode here isn't writing code — it's running the workflow you'd otherwise script in CI."
- "Same rules generate code, generate tests, and now generate the review. Closed loop."
- "Drop this in a CI job and every PR gets a `REVIEW.md` artifact before a human ever looks."
