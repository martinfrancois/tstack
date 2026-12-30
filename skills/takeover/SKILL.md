---
name: takeover
description: Use for takeover, take over, adopting a contribution or handling outside PRs as the maintainer. Covers PRs, batches, branches and agent threads.
---

# Takeover

A request for review alone stays a review. For outside PRs, also apply
[Contributor PRs](#contributor-prs) below and check trusted local instructions
for authorization scope before applying repository intake rules.

## Core handoff workflow

Take responsibility for finishing the original goal without defending an
existing implementation out of sunk cost. Treat handoffs as context, not proof:
verify against the actual code, live PR/branch head, reviews, and uncommitted
changes.

- **Branching:** For a replacement PR, import the original commits onto a new
  branch and add your fixes separately (unless in-place or stacked continuation
  was requested). Never overwrite unrelated work or edit the original PR
  without authorization.
- **Credit:** Preserve Git authorship and verified co-author trailers across
  replacements, rebases, and squashes (never guess emails; model attribution
  never replaces contributor credit). Credit the original contributors and link
  the original PR in the description.
- **Modernize and verify:** Use `modernize` to adapt to the current base and
  architecture, keeping the change minimal. Verify realistically against the
  original failure and actual user workflows (mocked tests alone do not prove
  runtime behavior), and state anything left unverified.
- **Ship:** Use `file-pr`, `babysit-pr`, and `leaving-comments`. Merge or
  close the original PR only when authorized. Report what you inherited, what
  you changed, proof, credit preserved, and any remaining decision.

## Contributor PRs

Apply to every PR in scope (including earlier intake-only closures). Use
`full-send` only when authorized; narrower instructions win. Missing
paperwork, assignment, or personal declarations are separate from technical
value: never attest for a contributor, leave their boxes exactly as they are,
and carry on.

**Land the contributor's own PR**, so that GitHub credits them with a merge.
Approve its held CI run only after reading the whole diff, finding it safe to
run, and checking that the run is for the head you read. Push needed fixes to
its branch when maintainer edits are allowed; an authorized takeover covers
that. Open a replacement PR only when a needed change cannot be pushed there, a
required check cannot pass there, or its parts must land separately, and name
that reason in the replacement. An unticked box, a missing template, or earlier
replacements for such gaps are no reason.

Read [examples](references/examples.md) and
[issue closure](references/hard-stops.md) before splitting or closing.

1. **Audit scope:** Inspect each PR's diff, history, linked issues, acceptance
   criteria, comments, and reviews (and check for unsafe code before running
   it). Try assigning an available linked issue to the author, recording what
   was missing at submission.
2. **Verify and salvage:** Supply missing evidence yourself. For speed claims,
   verify the changed path ran against the same baseline with representative
   inputs, timing scope, peak memory, and output/exit comparison. Keep useful
   independent pieces (fixes, tests, measurements, docs), fix defects, and drop
   harmful or unsupported parts.
3. **Prove every criterion before merge:** Test changed eligibility, limits,
   low-resource paths, fallbacks, concurrency, and error handling across all
   affected PRs. Never defer a correctness risk to a follow-up issue.
4. **Split issues cleanly:** Finish the linked issue in full when parts depend
   on each other. Split only when the delivered part stands alone and is fully
   verified: file a linked issue for the remainder (revision, paths, repro,
   evidence, priority, checks), narrow the original transparently, and close it
   only after verifying the merge. Never relabel an unmet goal as achieved.
5. **Describe accurately:** Match commit subjects, PR title, closing keywords,
   and final squash message to what actually survives. Follow the repo template
   and `file-pr`. On agent-filed replacement PRs, include value and
   merge-readiness percentages with reasons (leave agent-only fields to
   agents).
6. **Review, land, and verify:** Run independent review (`review-loop`) and CI,
   recheck the source head, merge through the permitted route, then verify the
   landed tree, commit SHAs, authors, trailers, and linked issue states. Close
   the superseded original only after useful work lands (close without landing
   only as a last resort when evidence rules out any worthwhile change).
7. **Reply and improve intake:** Reply on each original PR via
   `leaving-comments` in the first person: `@mention` the author, thank them
   for specific work, name landed commit short hashes immediately, explain any
   cuts/verified results/linked remainder, and kindly note actual intake gaps
   (template, claim/assignment, review box, commands). Fix systemic repo docs
   or templates if useful without duplicating existing guidance. Correct any
   earlier premature reply.
8. **Reconcile:** Privately verify every PR, acceptance criterion, attribution,
   reply, and follow-up, then report verified outcomes and limits to the
   maintainer.
