---
name: catch-up
description: Trigger this if the user says 'catch up' or 'catch me up'.
---

# Catch Up

Get the user back into flow on an old thread with minimal cognitive load, or
clear it out if the work is no longer needed.

A "catch up" request authorizes closing this thread's own PRs/issues, posting
the teammate handoff comment, rebasing with `--force-with-lease`, cleaning up
task-started resources, and settling on Drop. Never merge or close a teammate's
PR. Follow `leaving-comments` for every GitHub comment (preview and confirm
external comments, including close reasons).

## 1. Check if the work is still needed

Fetch latest `origin` and check live GitHub against the default branch: was our
PR already merged or closed, was the problem solved or obsoleted, is a core
teammate already further along, and does this still merit attention? Choose
**DROP** only when the evidence is clear; otherwise choose **CONTINUE**.

## 2A. DROP: close, notify, clean up, settle

1. **Close:** Close this thread's open PR(s) and obsolete issues we opened with
   a one-line reason. If closing in favor of a teammate's open PR, leave the
   shared issue open for their PR to close.
2. **Notify:** If closing in favor of a teammate's open PR, comment on their PR
   linking ours and asking them to let the user know if theirs won't merge.
3. **Clean up:** Stop only task-started processes and resources by recorded
   handle (task ID, verified PID, DB/branch name), never by port, process name,
   or pattern. Leave shared data and user-owned dirty worktree files untouched
   and note them. In T3 Code, call `unwatch_pull_request` if watching.
4. **Settle:** If every close and comment succeeded, call `t3_thread_organize`
   with `settle` as your last tool call in T3 Code, then post a brief receipt.
   On any failure, report the blocker and leave the thread unsettled.

## 2B. CONTINUE: modernize and ELI5

1. **Modernize:** Check base-branch changes for conceptual conflicts (APIs,
   invariants, deleted/moved paths). If the goal holds but the design no longer
   fits, stop before pushing and describe the smallest credible rewrite in the
   ELI5. Otherwise rebase onto the fetched base (use a disposable worktree if
   dirty), inspect `git range-diff`, run focused checks, and push with
   `--force-with-lease` against the pre-rebase head SHA (or rebase a clean local
   branch if no PR exists yet).
2. **ELI5:** Leave the thread unsettled and summarize in plain English for a
   15-second scan:
   - **What this is:** one sentence on the problem and why it still matters.
   - **Where it's at:** PR/issue link, what's built, rebase/rework status, and
     live CI/review state.
   - **What's left:** 1 to 3 bullets on actual blockers or remaining work.
   - **Next step:** one concrete action or single decision, recommendation
     first.
