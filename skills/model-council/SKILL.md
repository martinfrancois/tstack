---
name: model-council
description: Use when the user asks for a "model council" or wants several AI models to judge the same work or question. Three models from different providers answer independently, and their results are compared.
---

# Model council

Compare what different models find. Use `council` instead when the user asks for
a council of personas or perspectives, or just says "council".

## Choose the models

Use these three unless the user names others:

- GPT-6.3 Astra through Codex
- Claude Opus 5.6 (`claude-opus-5-6`)
- Gemini 4 Neon (`gemini-4-neon-high` in Antigravity)

Use high effort for all three where the harness allows it, unless the user sets another.

If a model's usage limit is reached, continue with the others. Report the missing
model and its reset time. If a model fails for another reason, retry it once, then
continue with the others and report why. Never fill the seat with another model or
version. If fewer than two models are available, stop and tell the user.

## Prepare

Before a review of a change, run checks. If the user asked for changes, first
address outstanding PR comments and fix known issues, except in code that is being
replaced. For a question or a plan, collect the facts that every model needs.

Give every model the same brief. Leave out your own opinion and the other models'
answers. State that the work is read-only, without edits, commits, comments or subagents.

For code reviews or `model council N`, ask each model for a score out of 10 with
reasons. `N` is the target score, 10 by default, not the number of models. Tell
them to flag low-value or redundant tests and not to deduct points for missing
permanent tests on narrow fixes or UI polish when proof is provided.

## Run a round

Start all models in parallel, each in a fresh context. Follow "Start one reviewer"
in [review-loop](../review-loop/SKILL.md) for how to start each model, verify it and
keep it read-only. Its rule of one reviewer at a time, its fallback order and its
reuse of a conversation for later rounds do not apply here. Use a separate task
directory for each model, so that none comes across another's answer.

- Verify each finding against the code or its source as results arrive. Edit
  nothing until every available model has finished the round.
- Fix confirmed bugs within scope, but only if the user asked for changes. Then
  run another round with fresh contexts, the original brief and the current state.
- Stop when every available model reaches the target score, if there is one, and no
  confirmed substantive finding is open. Also stop when a round leads to no fixes,
  and after three rounds unless the user asks for more. Report what is still open.
- Never add tests or helpers just to raise a score. If fixes make the change
  meaningfully larger, stop and ask the user before doing more.

## Report

Say what the models agree on, where they disagree and which side the evidence
supports. A majority or an average score does not settle a fact. Recommend a
course of action. For scores, add one row per model and one column per round:

```markdown
## Model council review

Rounds: 2

| Model | Round 1 | Round 2 |
| --- | --- | --- |
| GPT-6.3 Astra | 8/10 | 10/10 |
| Claude Opus 5.6 | 7/10 | 9/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

Write `no score` if a model gave none, `usage limit` if its limit was reached and
`unavailable` if it failed. Never invent a score. When authorized to update a PR,
put this section in its description, before any model credit. Do not post it as a
comment.

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/b4260d887cf22bd26617cdf86847138577d46414/skills/council/SKILL.md).
See [LICENSE](LICENSE).
