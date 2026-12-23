---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Delegated children never watch. Call
  `unwatch_pull_request` before handing off, blocking, or asking the user a
  question.
- **Outside T3 Code:** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input; use `--until green` when the repo has no Greptile or Macroscope, as
  the default `ready` waits for one of them; use the Monitor tool in Claude
  Code when available).

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Check open findings from earlier pushes as well as new feedback, including
  review summaries and outside-diff comments alongside inline threads. Verify
  every bot finding against the code before changing anything, and separate real
  breaks from CI flakes.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-comments`).
- Keep the PR small: prove each fix, keep a permanent test only if it clears the
  repo's testing bar (cite that bar when declining test asks), and prefer
  deleting or narrowing code. If review fixes grow the PR meaningfully, stop and
  check with the user.

## Base branch and merge

- Run `git fetch` and check the base branch before calling the PR ready or
  merging (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if
  `BEHIND`, `DIRTY`, or if new base commits touch this PR's files.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
