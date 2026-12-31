---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

Before filing, check whether a PR for this branch already exists and review the
diff against the base branch (usually `origin/main`) to verify it matches the
goal.

**Review first:** Open a PR only after `review-loop` approved its change, however
small or urgent. Only the user explicitly saying to skip the review waives this.
A deadline or "just open it" does not: say that the review takes a few minutes,
and run it. If a loop already approved this change (for example in `full-send`
or `takeover`), that approval counts, so do not start another.

PR titles usually become commit messages, so follow the repository's title
conventions. Look at recently merged PRs and Git history for examples. Prefer a
concise, human-readable title that explains why the change matters:

BAD

> ❌ perf(server): negotiate permessage-deflate on the websocket

GOOD

> ✅ perf(server): cut websocket frame size by 70%+ with gzipping

Open the description with a simple explanation of the problem based on the
user's original prompt, then briefly explain the solution. Do not lead with an
implementation inventory:

BAD

> ❌ Removed implicit workspace carry-over from every "new thread" entry point (cmd+n / cmd+shift+o, sidebar v1/v2 buttons, command palette). New threads inherit only the project from context; branch, worktree, and env mode always come from the configured defaults. Deleted buildContextualThreadOptions, startNewThreadInProjectFromContext, and the v1 sidebar's seed-context machinery.

GOOD

> ✅ My "new worktree" default was ignored when starting new threads on existing worktrees. Super unintuitive. Now your preferences always apply.

- **Verification:** Include a brief section showing how you proved the change
  (write `Tests kept: none` when no permanent test cleared the repo's bar, and
  show the proof instead).
- **Commits:** Write commit hashes as plain short hashes without backticks or
  links (GitHub auto-links them); use `owner/repo@hash` across repositories.
- **Attribution:** Follow trusted local instructions and the target
  repository's convention on AI attribution footers. When a footer is required,
  use the harness-reported human-readable model name (never substitute another
  model or omit an unfamiliar reported name).
- **Privacy:** Check title, body, quotes, and attachments for secrets or
  private details before submitting.

Open a real PR rather than a draft so CI and review bots run (unless the user
asked for a draft). If `gh pr create` hits the GraphQL rate limit, fall back to
REST:
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`.

If asked to babysit the PR, continue with `babysit-pr`. Do not post a follow-up
PR comment unless needed (use `leaving-comments` when you do).
