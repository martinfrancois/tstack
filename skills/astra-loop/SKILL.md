---
name: astra-loop
description: Run a bounded code review and fix loop with GPT-6.3 Astra when the user asks for "astra loop" or "astra-loop" on a PR or local change.
---

# Astra loop

Use one GPT-6.3 Astra reviewer. Verify each finding yourself and keep fixes small.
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

## Start one reviewer

Use GPT-6.3 Astra unless the user explicitly requests another version.
Verify availability and select the exact model. If unavailable, report the
blocker without substituting another model.

- In Codex, check `list_agent_models`. Use `spawn_agent` with `fork_turns="none"`
  and `model="gpt-6.3-astra"` for the default version. Keep its ID and use
  `followup_task` for later rounds. Honor the user's effort setting if specified.
- In T3, call `orchestrator_capabilities` directly if necessary. Use the
  advertised matching model with `delegate_task`, role `review`, mode `async`.
  Save each task ID and use a fresh client request ID each round. Keep the
  child thread ID for storage only. Avoid direct thread creation or messages.
- In Claude Code, Gemini or Antigravity, use a native reviewer only if it
  runs the requested model. Otherwise use the local Codex CLI from the
  repository. Send the brief on stdin and read the returned thread ID from
  the JSON events. Keep it private. Use the same thread on later rounds.

```sh
# First round
codex exec --sandbox read-only --model gpt-6.3-astra --json -
# Later rounds
codex exec --sandbox read-only --model gpt-6.3-astra --json resume "$thread_id" -
```

Replace the example model only when the user names another version. Verify
the selected model and use a private task directory under `/var/tmp` for
any saved review output. Do not run a second review skill alongside Astra.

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
- Rerun checks and `git diff --shortstat <base>`. Trim unnecessary growth.

## Repeat only when needed

Allow three rounds total. Extend to five only at the user's request or while
evidence supports an open blocker or should involving security, permissions,
authentication, data loss, state, or concurrency.

Round one covers the full change. Repeat only for an open blocker or should,
a behavior change, or missing approval on the current behavior diff. Send the
original brief, ledger, same base diff, and changes since the prior round.
Ask Astra to review only changed code and open IDs, marking each resolved or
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
and Astra's approval. Merge only with authorization and after repository checks.

Report rounds, model, changes prompted by review, before and after diff size,
fixed and declined findings with reasons, usage if available, and push status.

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/1b7c50ecfdd85154180fa0282a75a7f635ea451e/skills/sol-loop/SKILL.md).
See [LICENSE](LICENSE).
