---
name: review-loop
description: Run a bounded code review and fix loop with an independent model when the user asks for "review loop" or "review-loop", or by its old names "astra loop" and "sol loop", on a PR or local change.
---

# Review loop

Have one independent model review your code in a loop before (or after) opening
a PR. Make the smallest fixes to resolve real bugs, push back on scope creep,
and stop to check with the user if review fixes grow the change meaningfully.
The reviewer is strictly read-only (no edits, commits, pushes, comments, or
subagents).

## Choose the reviewer

Use the first model whose usage is not exhausted (old names "astra loop" and
"sol loop" do not pin a model):

1. GPT-6.3 Astra through Codex
2. Claude Opus 5.6 (`claude-opus-5-6`)
3. Gemini 4 Neon at high effort (`gemini-4-neon-high` in Antigravity)

Before each Astra round, run `python3 scripts/codex-usage` from the
`review-loop` skill's directory. It reads the account of the plain `codex`
command, so skip this check if the review may use another one (T3 Code lists
several Codex instances or runs it on another machine). On exit 3 (used up),
skip Astra and say until when. Otherwise, continue.

Move down only when a usage limit or quota is exhausted or a T3 Code task never
starts. Skip that model for the rest of the task and report why, with any reset
time. Timeouts, busy errors, short rate limits, or auth errors are not quota
exhaustion: retry or report them. If the user names a model, use only that one
and report if unavailable. Never substitute an unlisted model. If all three are
unavailable, stop and report the earliest known reset (no approval).

If the reviewer changes mid-loop, give the new model the original brief, full
diff, and ledger (keeping the existing round budget).

## Start one reviewer

Use the first available route for the chosen model, verify its exact model ID,
and honor any user-specified effort. Never run a second reviewer alongside it.

- **T3 Code** (all three): call `orchestrator_capabilities` if needed, then
  `delegate_task` with `role: "review"` and `mode: "async"`. After each start,
  stay in your turn for about 3 minutes, then call `task_status` once, despite
  T3's advice not to poll. `queued` or `starting` means the review has not
  started, even when `workState` is `working`: report it that way, never as
  running. Stop it with `task_cancel` and treat the model as unavailable.
- **Codex** (Astra): check `list_agent_models`, use `spawn_agent` with
  `fork_turns="none"` and `model="gpt-6.3-astra"`, then `followup_task` for
  later rounds.
- **Claude Code** (Opus): start one fresh `Agent` (`model: "opus"`, no fork)
  and verify its exact model ID is `claude-opus-5-6` (else use the CLI below).
  Use `SendMessage` for later rounds.
- **CLI fallback** (run from the repo, allow several minutes, keep briefs/logs
  in `mktemp -d /var/tmp/review.XXXXXX` outside the repo, set `task`, `id`, and
  `read_only` in every shell call that uses them, and resume by ID):

```sh
# Astra (ID: thread_id in first JSON event)
codex exec --sandbox read-only --model gpt-6.3-astra --json - < "$task/brief.md"
codex exec --sandbox read-only --model gpt-6.3-astra --json resume "$id" - < "$task/round2.md"

# Opus (ID: session_id; modelUsage names the answering model)
claude -p --model claude-opus-5-6 --tools "Read,Grep,Glob" --strict-mcp-config --output-format json < "$task/brief.md"
claude -p --model claude-opus-5-6 --tools "Read,Grep,Glob" --strict-mcp-config --output-format json --resume "$id" < "$task/round2.md"

# Gemini (ID: conversation_id)
read_only='{"permissions":{"allow":["read_file(*)"]}}'
agy --model gemini-4-neon-high --mode plan --settings "$read_only" --add-dir "$task" \
  --output-format json -p "Read $task/brief.md and follow it." < /dev/null
agy --model gemini-4-neon-high --mode plan --settings "$read_only" --add-dir "$task" \
  --output-format json --conversation "$id" -p "Read $task/round2.md and follow it." < /dev/null
```

For CLI Opus and Gemini, embed the diff and `git status --short` in the brief
(replacing the "Run" line with "Use only your file reading and search tools.
The diff is below."). Gemini cannot search, so also include `git ls-files` and
found callers. Never pass `--dangerously-skip-permissions`. An empty answer or
`denied_actions` is a failed review even on exit 0.

Leave scoped files untouched while the reviewer runs. On failure or timeout,
cancel, confirm stop, and retry with the ledger. Silence is never approval.

## Budget and scope

- Up to 3 rounds (up to 5 for security, auth, permissions, data loss, state, or
  concurrency while an evidenced blocker/`should` remains open, or if asked).
- Stop early if a round returns only nits, or if edits are only docs, comments,
  formatting, or trimming redundant tests.
- Check `git status --short` and keep unrelated edits out of scope (ask if they
  overlap). Find the base commit (`git fetch origin`, then
  `git merge-base HEAD origin/<base>` or `HEAD` for uncommitted work; for a PR,
  verify HEAD matches `gh pr view <n> --json baseRefName,headRefName,headRefOid`).
  Run relevant checks before review and note missing or pre-failing checks.

## Review brief

```text
Review only. Do not edit, commit, push, post comments, or start subagents.
Repo: <abs path>, base <sha>, head <sha>.
Intent: <1-2 sentences>. Out of scope: <exclusions>. Checks: <results>.
Run `git diff <base> [-- <paths>]` and `git status --short`, and read relevant
untracked files and surrounding code. Find real bugs, broken callers, or gaps
in intent. Skip style unless it hides a bug. Favor the smallest fix, including
code, guards, or redundant tests to delete, trim, or fold. Ask for a permanent
test only for a realistic regression that existing checks miss.
Severity: blocker (intended case broken), should (real bug callers will hit),
nit (everything else).
Reply: VERDICT: APPROVE or CHANGES, plus findings with stable IDs (e.g. S1),
severity, file:line, evidence, and smallest fix.
```

## Handle findings and follow-up rounds

Keep a private ledger of rounds, finding IDs, severities, outcomes, evidence,
and exposed model/usage info.

- Verify every finding and severity yourself (rare cases, unrelated paths,
  minor perf costs, and bare "add a test" asks are nits regardless of label).
- **Agree:** Make the smallest fix (prefer deleting/narrowing over new helpers
  or options) and prove it; keep a permanent test only if it clears the repo's
  bar, never for nits.
- **Disagree / decline:** Give concrete evidence (`file:line` or output), or
  decline nits/out-of-scope items in one line as follow-ups.
- Rerun checks and `git diff --shortstat <base>`.

Run another round only while a blocker/`should` is open or behavior code
changed after the last review. Send the original brief, ledger, base diff, and
changes since the last round, asking the reviewer to check only open IDs and
changed code (`resolved` or `still open: <reason>`).

## Finish

Require `APPROVE` on current behavior with no open blockers or `should` items.
If an item stays disputed after two replies or the budget ends, summarize both
sides for the user (hitting the budget is not approval).

Do not push during the loop. Push after approval only when authorized. When
pushing to a PR, add a review note above any attribution footer with round
count, verified model, effort if known, and approval. Summarize rounds, models
used (and any fallback reason), diff size before/after, changes, declined
findings, and push status.

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack/blob/b4260d887cf22bd26617cdf86847138577d46414/skills/sol-loop/SKILL.md).
See [LICENSE](LICENSE).
