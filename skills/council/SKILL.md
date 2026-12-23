---
name: council
description: Use when the user requests a council, except a "model council" or a council of different AI models, which is the model-council skill. Have independent personas tackle the same request from different perspectives, then compare their evidence and disagreements.
---

# Council

## Establish the request and audience

Before auditing, address known issues and outstanding PR comments in scope and
run checks (skip fixes to code being replaced). Route GitHub comments through
`leaving-comments`.

For repository work, identify who uses the project and who the change affects
(check README, examples, public APIs, issues, or contribution docs). Pass the
audience evidence, goal, constraints, and actual workflow to every member,
labeling any assumptions.

## Choose the members

Pick personas with distinct responsibilities, incentives, and failure modes,
independent of model or provider:

- Default to 3 to 6 members; honor an explicit count even outside that range.
- Keep every named member. If the user says "only", "exactly", "no others", or
  "consisting solely of" (or already filled an explicit count), add no others.
  Otherwise fill to the target count only with perspectives that add something
  new.
- Give each member a distinct question and trade-off grounded in the audience,
  including a credible counter-case against the leading idea.

## Work independently

Run one fresh-context delegate per persona (native subagents or T3
`delegate_task`), withholding other members' answers and your preferred outcome
until all independent answers arrive. Keep reviews read-only and leave files
unchanged while anyone reviews the checkout. If slots are limited, batch without
shrinking the roster; if delegation is unavailable, disclose it and label
simulated passes instead of claiming independent agents ran.

For code review, ask for a score out of 10 with reasons. Tell members to flag
redundant tests and not deduct for missing permanent tests on narrow fixes, UI
polish, or exotic edges when verification proof is provided. Verify findings as
they arrive. Skip waiting for members marked non-blocking and record no score
for late replies.

## Compare and report

Test the strongest objection against the evidence and challenge shared
assumptions when everyone agrees for the same reason. Preserve credible dissent,
explain which audience bears each cost, and recommend a course of action. A vote
or average score never settles a factual dispute.

For authorized implementation work, fix confirmed in-scope issues and rerun
rounds until substantive concerns are resolved (or present the trade-off if
disagreement persists without new evidence). Never add tests or helpers just to
chase nits or higher scores; if review fixes grow the change meaningfully, stop
and check with the user.

For code reviews, report rounds and a table with one row per persona and one
column per round (write `no score` if omitted; never invent one). When
authorized to update a PR, place it under `## Council review` in the PR
description before any attribution footer (never as a separate comment).
