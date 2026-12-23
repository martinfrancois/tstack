---
name: review-loop
description: Run a bounded code review and fix loop with an independent model when the user asks for "review loop" or "review-loop", or by its old names "astra loop" and "sol loop", on a PR or local change.
---

# Review loop

Use one independent reviewer at a time. Verify each finding yourself and keep fixes small.
The reviewer reads code and reports findings. It never edits, posts, pushes, or delegates.

## Set the scope

Run `git status --short`. Keep unrelated work intact. Restrict the review to the
changed paths when they separate cleanly. Ask if you cannot isolate the change.

Fetch the base with `git fetch origin` when available.

- For a PR, run `gh pr view <n> --json baseRefName,headRefName,headRefOid`.
  Switch branches only in a clean checkout. Verify HEAD matches the PR head
  or is ahead only by this change. Use `git merge-base HEAD origin/<baseRefName>`.
- For local work, use the merge base with the remote default branch. Without a
  remote, use the base the user names or HEAD for uncommitted changes alone.

Use the same `git diff <base> -- <paths>` throughout. Include relevant untracked
files separately. Record the initial shortstat. State intent and exclusions in
one or two sentences. Run covering checks. Fix new failures before review and
disclose pre-existing failures or unavailable checks.

## Choose the reviewer

Use the first model in this list whose usage is not used up:

1. GPT-6.3 Astra through Codex
2. Claude Opus 5.6 (`claude-opus-5-6`)
3. Gemini 4 Neon at high effort (`gemini-4-neon-high` in Antigravity)

Move down only when the provider says that its usage limit or quota is reached,
for example "You've hit your usage limit". Skip that model for the rest of the
task and record the reset time it gives. A timeout, a busy model, a short rate
limit or a sign-in problem is not a used-up limit. Retry it or report it.
If all three are used up, stop and report the earliest reset. There is no approval then.

If the user names a model, use only that one and report the blocker if it is
unavailable. The old names "astra loop" and "sol loop" alone do not name a model.
Never use a model or version that is neither named nor in the list.

When the reviewer changes during a loop, give the new one the original brief,
the full diff and the ledger. Its first round covers the full change. The round
budget carries on.

## Start one reviewer

Use the first way that your harness offers for the chosen model. Verify the
exact model. Never start a second reviewer alongside it.

- **T3 Code**, for all three models: call `orchestrator_capabilities` directly if
  necessary. Use the advertised matching model with `delegate_task`, role
  `review`, mode `async`. Save each task ID and use a fresh client request ID
  each round. Keep the child thread ID for storage only. Avoid direct thread
  creation or messages.
- **Codex**, for Astra: check `list_agent_models`. Use `spawn_agent` with
  `fork_turns="none"` and `model="gpt-6.3-astra"`. Keep its ID and use
  `followup_task` for later rounds.
- **Claude Code**, for Opus: start one fresh `Agent` with `model: "opus"` and no
  fork, so that it does not inherit your conclusions. Have it report its exact
  model ID. If it is not `claude-opus-5-6`, use the command line below. Keep its
  ID and use `SendMessage` for later rounds.
- **Anywhere else**: use the command line tool of the chosen model, below.

Honor the user's effort setting if specified. Keep the brief and any saved
output in a private task directory, never in the repository. Create it with
`mktemp -d /var/tmp/review.XXXXXX`.

### Command line reviewers

Run these from the repository and allow several minutes for each round. Keep
the returned ID private and use the same conversation on later rounds. Set `task`,
`id` and `read_only` in every shell call that uses them.

```sh
# Astra. The ID is thread_id in the first JSON event.
codex exec --sandbox read-only --model gpt-6.3-astra --json - < "$task/brief.md"
codex exec --sandbox read-only --model gpt-6.3-astra --json resume "$id" - < "$task/round2.md"

# Opus. The ID is session_id. modelUsage names the model that answered.
claude -p --model claude-opus-5-6 --tools "Read,Grep,Glob" --strict-mcp-config --output-format json < "$task/brief.md"
claude -p --model claude-opus-5-6 --tools "Read,Grep,Glob" --strict-mcp-config --output-format json --resume "$id" < "$task/round2.md"

# Gemini. The ID is conversation_id.
read_only='{"permissions":{"allow":["read_file(*)"]}}'
agy --model gemini-4-neon-high --mode plan --settings "$read_only" --add-dir "$task" \
  --output-format json -p "Read $task/brief.md and follow it." < /dev/null
agy --model gemini-4-neon-high --mode plan --settings "$read_only" --add-dir "$task" \
  --output-format json --conversation "$id" -p "Read $task/round2.md and follow it." < /dev/null
```

Opus and Gemini can only read files here, which keeps them from changing
anything. Put the output of the diff command and `git status --short` into the
brief and replace its "Run" line with "Use only your file reading and search
tools. The diff is below." Do the same with the new diff on later rounds.
Gemini cannot search either, so add the output of `git ls-files` and the callers
you found. Never add `--dangerously-skip-permissions`. An empty answer or
`denied_actions` in the output is a failed review, even if the exit code is 0.

Wait for the completion notice. Leave scoped files untouched while the reviewer
works. Never poll or start a parallel review. On failure or timeout, cancel,
confirm the reviewer stopped, then retry with the ledger. Silence gives no approval.

Give the reviewer this brief with the placeholders filled in.

```text
Review only. Do not edit, commit, push, post comments, or start subagents.
Repository <absolute path>, base <sha>, head <sha>.
Intent <intent>. Out of scope <exclusions>. Checks <results>.
Run <diff command> and git status --short. Read relevant untracked files
and surrounding code. Look for bugs, broken callers and gaps in the intent.
Ignore style unless it hides a bug. Name the smallest fix, including code
or redundant tests to delete, trim or fold. Request a permanent test only
for a realistic regression that existing coverage misses.
Use blocker for a broken intended case, should for a real in-scope bug
callers will hit, and nit for everything else.
Return VERDICT: APPROVE or CHANGES. Give each finding a stable ID such as S1,
severity, file and line, evidence, and the smallest fix.
```

## Resolve findings

Keep a private ledger of rounds, finding IDs, severity, outcomes, and evidence.
Record reviewer ID, provider, model, effort and usage only when exposed.

- Confirm each claim and severity. Treat rare cases, unrelated paths, minor
  performance costs and unsupported test requests as nits.
- For confirmed bugs, make the smallest fix and reproduce the case to verify it.
  Keep permanent tests only when the repository's testing criteria justify them.
  Remove throwaway repro tests after verification. Never add tests for nits.
- Give file and line references or test output for disagreements. Record a
  short reason for each declined nit or out-of-scope item and list follow-ups.
- Rerun checks and `git diff --shortstat <base>`. Trim unnecessary growth. If
  review fixes still make the change meaningfully larger, stop and ask the user
  before doing more.

## Repeat only when needed

Allow three rounds total. Extend to five only at the user's request or while
evidence supports an open blocker or should involving security, permissions,
authentication, data loss, state, or concurrency.

Round one covers the full change. Repeat only for an open blocker or should,
a behavior change, or missing approval on the current behavior diff. Send the
original brief, ledger, same base diff, and changes since the prior round.
Ask the reviewer to check only changed code and open IDs, marking each resolved or
still open with a reason. Stop on nits alone. Documentation, comment or
formatting changes and trimming low-value tests need no further round.

## Finish

Require approval on current behavior, no open blockers or shoulds, and no
remaining concerns of your own. If an item stays disputed after two replies
or the budget ends without agreement, summarize both positions and let the
user decide. Exhausting the budget gives no approval.

Keep changes local during review. After agreement, push only when authorized
to push, ship or update the PR. If pushing to a PR, add a review note above
the model disclosure with the round count, verified model, effort if known,
and the reviewer's approval. Merge only with authorization and after repository checks.

Report rounds, each model used and why it changed, changes prompted by review, before and after diff size,
fixed and declined findings with reasons, usage if available, and push status.

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/b4260d887cf22bd26617cdf86847138577d46414/skills/sol-loop/SKILL.md).
See [LICENSE](LICENSE).
