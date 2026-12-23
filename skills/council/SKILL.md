---
name: council
description: Use when the user requests a council, except a "model council" or a council of different AI models, which is the model-council skill. Have independent personas tackle the same request from different perspectives, then compare their evidence and disagreements.
---

# Council

## Establish the request and audience

Give every member the same goal, constraints, and relevant evidence. Keep
the user's decision separate from any proposed solution. For an audit, address
known issues and outstanding feedback within scope and run covering checks
before handing off the implementation. Skip fixes to work the user plans to
discard. Route any GitHub comments through `leaving-pr-comments`.

For repository work, first identify who uses the project and who the change
affects. Check the README, examples, quickstart, public APIs, issue reports
and contribution docs as relevant. Distinguish end users, integrators and
operators when their needs differ. State the evidence for the audience and
label assumptions. If uncertain, give members plausible alternatives to test.
Include the audience and the user's actual workflow in every member's brief,
even when the user chose the entire roster.

## Choose the members

Use personas with different responsibilities, incentives and failure modes.
Choose by perspective, independent of model, provider or harness.

- Default to 3 to 6 members. Honor an explicit count even outside that range.
- Keep every named member. If the user says "only", "exactly", "no others",
  "consisting solely of" or equivalent, use precisely that roster, even if it
  has fewer than three or more than six members. An explicit count already
  filled by named members also leaves no room for additions.
- Otherwise treat named members as the starting roster. Fill to the requested
  count or at least three by default. Add others within the limit only when
  they bring a missing perspective. Keep all named members if more than six
  are explicitly listed. Ask about genuinely conflicting instructions.
- Give each member a distinct question and a trade-off to investigate.
  Prefer roles grounded in the audience. For example, a CLI change might need
  a first-time user following the quickstart, an operator protecting unattended
  jobs, and a maintainer assessing long-term compatibility. Check whether two
  roles would make the same assumptions. Change the brief or replace a
  discretionary role if so. Include a credible case against the leading idea.

## Work independently

Use a separate delegate per persona with a fresh context when available.
Use native subagents or T3's `delegate_task`. Give each the original request,
the audience evidence, its role and a shared snapshot of the work. Ask each to
perform the task from that perspective, cite evidence, describe a cost to the
audience, and identify what would change its conclusion. Withhold other
members' answers and your preferred outcome until independent answers arrive.
Keep reviews read-only. If slots are limited, run independent batches without
shrinking the roster. If delegation is unavailable, disclose the limitation
and clearly label separate simulated passes. Never claim independent agents ran.

For code review, request a score out of 10 with reasons. Flag redundant tests.
When the author supplies verification, avoid deductions for missing permanent
tests on narrow fixes, minor UI polish or exotic edge cases. Verify findings
as they arrive. Leave files unchanged while anyone reviews the same checkout.
If the user marks a member non-blocking, proceed without waiting and treat a
late response as feedback without recording a score.

## Compare and report

Compare the independent results before sharing them. Test the strongest
objection against the evidence and invite a challenge to a shared assumption
when everyone agrees for the same reason. Preserve credible dissent, explain
which audience bears each cost, and recommend a course of action. A vote or
average score alone cannot settle a factual dispute.

For authorized implementation work, fix confirmed in-scope problems and have
the council reassess the changes. Count each full pass as one round. Finish
when substantive concerns are resolved. If disagreement persists without new
evidence, report the trade-off for the user to decide. Avoid scope growth,
extra tests and new helpers solely to satisfy optional nits or raise scores. If
review fixes still make the change meaningfully larger, stop and ask the user
before doing more.

For code reviews, report rounds and a table with one row per persona and one
column per round. Write `no score` for a missing score. Never invent one.
When authorized to update a PR, put the results under `## Council review` in
its description before the model and harness credit. Do not post a separate
comment. Otherwise put the results in the final reply.
