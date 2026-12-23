---
name: model-council
description: Use when the user asks for a "model council" or wants several AI models to judge the same work or question. Three models from different providers answer independently, and their results are compared.
---

# Model council

Compare what different models find. Use `council` instead for a council of
personas or perspectives.

## Choose the models

Use these three at high effort unless the user names others:

- GPT-6.3 Astra through Codex
- Claude Opus 5.6 (`claude-opus-5-6`)
- Gemini 4 Neon (`gemini-4-neon-high` in Antigravity)

Before each round, check Astra's usage as in "Choose the reviewer" in
[review-loop](../review-loop/SKILL.md). If a model's usage limit is reached or
its T3 Code task never starts, skip it in every round, continue with the others,
and report why, with any reset time. If a model fails for another reason, retry
once, then continue and report why. Never substitute another model or version.
Stop and tell the user if fewer than two models are available.

## Run rounds

Before reviewing a change, run checks. If the user asked for changes, first
address outstanding PR comments and known issues (except in code being
replaced). Give every model the same brief without your opinion or other
models' answers, stating the work is read-only (no edits, commits, comments, or
subagents).

For code reviews or `model council N` (`N` is the target score, 10 by default),
ask each model for a score out of 10 with reasons. Tell them to flag low-value
or redundant tests and not deduct for missing permanent tests on narrow fixes
or UI polish when proof is provided.

Start all models in parallel in fresh contexts, using "Start one reviewer" in
[review-loop](../review-loop/SKILL.md) (ignoring its serial, fallback, and
conversation-reuse rules). Give each model its own task directory.

- Verify each finding against the code as results arrive, without editing files
  until every available model finishes the round.
- Fix confirmed in-scope bugs only if the user asked for changes, then run a
  fresh round. Stop when all available models reach the target score with no
  open substantive findings, when a round leads to no fixes, or after three
  rounds unless asked for more.
- Never add tests or helpers just to raise a score. If fixes grow the change
  meaningfully, stop and check with the user.

## Report

Summarize agreements, disagreements, and which side the evidence supports (a
majority or average score does not settle a fact), then recommend an action.
Include a score table (`no score`, `usage limit`, or `unavailable` as needed;
never invent a score):

```markdown
## Model council review

Rounds: 2

| Model | Round 1 | Round 2 |
| --- | --- | --- |
| GPT-6.3 Astra | 8/10 | 10/10 |
| Claude Opus 5.6 | 7/10 | 9/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

When authorized to update a PR, put this section in the PR description before
any attribution footer (never as a separate comment).

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/b4260d887cf22bd26617cdf86847138577d46414/skills/council/SKILL.md).
See [LICENSE](LICENSE).
