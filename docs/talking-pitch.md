# Talking Pitch

Short, reusable narratives the speaker can drop into any segment of the workshop.

## The 30-Second Elevator

> "Most teams treat GitHub Copilot as autocomplete. The teams that get 10× value treat it as a colleague that can read the repo's standards. Today we'll watch the same Copilot evolve through five maturity stages on one ToDo app — and you'll leave with a template repo you can fork on Monday."

## The 90-Second Pitch

> "Three years ago, the question was: 'Should we use AI to write code?' Today the question is: 'How do we use AI to write code that meets *our* bar?'
>
> The answer isn't longer prompts. It's repo engineering: instructions that travel with the codebase, skills that bottle recurring procedures, and an agent loop that builds and tests itself.
>
> In the next hour I'll show you the same prompt produce garbage and then produce production-shaped code — not by changing the prompt, but by changing the repository around it.
>
> By the end you'll have a template repo, a runbook, and seven copy-paste prompts that demonstrate the maturity ladder on your own stack."

## The Maturity Ladder

1. **Prompting** — "Type your wish, hope for the best."
2. **Contextual prompting** — "Give Copilot stack, shape, and constraints."
3. **Repo instructions** — "Move the context out of the prompt and into the repo."
4. **Skills** — "Bottle recurring procedures so quality is repeatable."
5. **Agent mode** — "Hand the keyboard to Copilot for multi-step work; review the diff."

## The Three Things to Tell Your CTO

1. **Prompt engineering doesn't scale. Repo engineering does.** One person writes `.github/instructions/*.md`; the entire team benefits forever.
2. **Standards become executable.** The same rules that generate code also review it. Drift gets caught in the loop, not in the PR queue.
3. **The agent is the new junior dev.** Same supervision model: clear standards, small reviewable PRs, fast feedback. The difference is throughput.

## The Sentence That Changes Audiences

> "Same model. Same Copilot. The only thing we changed was the repo."

Use it at least three times: after Demo 3, after Demo 5, in the wrap.

## Counterpoints (have these ready)

- **"What about hallucinations?"** → "Tests catch them. Skills cite specific rules. Reviews flag them. Hallucinations don't disappear; they get filtered like any other defect."
- **"What about security?"** → "`security.instructions.md` is enforced on generation *and* on review. Same rules. We're more consistent than humans, not less."
- **"What about lock-in?"** → "Instruction and skill files are plain Markdown. They survive any tooling change."
- **"What about junior devs not learning?"** → "Juniors see *better* code earlier, with cited reasons. The standards are the curriculum."

## The Close

> "You came in with a tool. You're leaving with a practice. The template's at [repo URL]. Fork it, swap the stack, and your team starts Monday at level 3."
