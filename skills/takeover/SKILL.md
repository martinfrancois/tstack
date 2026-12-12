---
name: takeover
description: Use for takeover, take over, adopting a contribution or handling outside PRs as the maintainer. Covers PRs, batches, branches and agent threads.
---

# Takeover

A request for review alone stays a review. For an outside PR, also follow
[Contributor PRs](#contributor-prs) below. Check trusted user instructions
for the scope of the takeover before applying repository intake rules.

Take responsibility for finishing the original goal while preserving the
original contributors' credit. Do not defend an implementation just because
another agent already built it.

Read the source PR, branch, or thread, including review findings and the user's
later corrections. Resolve the handoff to the actual code and current head,
and account for uncommitted work. Treat the handoff as context, not proof.

For a replacement PR, import the original commits onto a new branch and add
your fixes separately. Honor an explicitly requested in-place or stacked
continuation instead. Do not overwrite unrelated work or change the original
PR without authorization.

Preserve Git authorship and existing co-author trailers. Credit the original
contributors in the PR description and link the original PR when there is one.
If the work will be squashed, preserve human author/co-author credit in the
merge commit too, using verified identities rather than guessed emails. Model
attribution is not a substitute for contributor credit.

Use `modernize` to update the continuation against its intended base and
current architecture. Rework what is necessary to finish the same goal, not
unrelated features. Simplify the implementation without dropping intended
behavior or surfaces. Recheck the source PR too: it may have improved while
you were working.

Independently verify the original failure and realistic workflows, following
repository guidance and permissions. Green mocked tests do not prove the user
experience works. State what remains unverified.

When the requested finish includes a PR, use `file-pr` to file or update it,
then `babysit-pr` rather than stopping at creation. Use `leaving-pr-comments`
for replies. Merge or close the original PR only when authorized.

Report what you inherited, what you changed, how you verified it, how credit
was preserved, and any remaining decision.

## Contributor PRs

Apply the following steps to each submission in the batch, including earlier
closures for the same reason. Check the destination, the user's instructions
and the repository's actual requirements. Use `full-send` when the user has
authorized that workflow. Respect narrower instructions. A missing assignment,
template or personal declaration is a separate question from technical value.
Never attest on a contributor's behalf. When authorized, use a replacement PR
with its own truthful declarations to finish useful work.

Use the scope of the user's authorization for assignment, publication, issue
changes and merging. If a step requires further approval, prepare the work and
obtain that approval before acting. Follow `leaving-pr-comments` for replies.

1. List the requested PRs, including any closed prematurely for the same reason. Read each
   current diff, history, issue, comments, review summaries and threads. Check for competing
   work, newer commits and unsafe code before running it. Record each promised outcome,
   including every acceptance criterion of each issue the PR claims to close.
2. Check whether the author holds the issue. Try assigning an available issue to them,
   verify the result and leave other assignees in place. Continue if GitHub refuses.
   Record what was missing when submitted so an edit or assignment won't hide it.
3. Supply missing evidence yourself. Run the checks you would otherwise ask for. Reproduce
   the problem and compare the proposal with the same baseline. For speed claims, verify
   the changed path ran, use representative inputs and comparable builds, repeat noisy
   measurements, record timing scope and peak memory, and compare outputs and exit status.
   Distinguish forecasts, kernel results and end-to-end observations.
4. Inspect each independent contribution, including unadvertised fixes, tests, measurements
   and documentation. Adapt a sound idea to current code. Fix defects, trim harmful or
   unsupported parts and keep useful pieces. Preserve Git authorship, verified co-author
   trailers and links across replacements, rebases and squashes. A new unrelated solution
   earns no credit as part of this PR. Use `modernize` for the continuation.
5. **Before merge**, check every linked criterion against evidence. Test changed eligibility,
   limits, low-resource paths, fallback, concurrency and error handling where affected.
   A fast happy path leaves those questions open. Check all other affected PRs for the same
   gap. Fix regressions and rerun checks. If proof is blocked, keep the work open and state
   what is missing. Never defer a correctness risk to a contributor or follow-up issue.
6. Finish the linked issue in full when the parts depend on each other. Split only when the
   delivered part stands alone, all its behavior is verified and the remainder is safe to
   defer. Preserve the original goal and acceptance criteria. Find or create a linked issue
   just for the remainder, with revision, paths, reproduction, evidence, priority and checks.
   Narrow the original transparently to the delivered part and link both ways. Use partial
   references until the split is real. Close the covered issue only after verifying the
   merge. For an earlier merge, audit and repair the issue and any incorrect reply now.
   Never relabel an unmet goal as achieved.
7. Make commit subjects, bodies, PR title, closing keywords and final squash message describe
   exactly what survives. Include any material scope change. Follow the repository template
   and `file-pr`. For AI-prepared replacements disclose harness and model. For multiple
   models give each role, including review and subagents. For agent-filed PRs include two
   percentages with reasons, one for value and one for merge readiness. Leave agent-only fields to agents.
8. Run independent review and CI on the final diff. Use `babysit-pr` and inspect all findings.
   Recheck the source head. Merge through the permitted route, then verify the target tree,
   landed commit IDs, authors, trailers and linked issue states. Close a superseded original
   after the useful work lands. Close without landing anything only as a last resort when
   evidence rules out a worthwhile contributor-derived change.
9. Use `leaving-pr-comments`. Reply on each original PR in the first person. Mention the
   author, thank them for specific work, then immediately link the actual landed commit
   hash or hashes. Explain what changed and why, including cuts, verified results and any
   linked remainder. For a closure without a merge, give measured reasons. Correct your
   own premature replies, removing wrong ones and replacing them once verified. Preserve
   others' comments. Never claim a check, assignment or benefit you didn't verify.
10. Kindly address actual omissions for next time, including template link, claim first and
    wait for assignment, review box after reading the diff, or commands and evidence.
    For every omission consider what would help a coding agent get it right at submission.
    Implement a proportionate fix where useful, such as agent instructions, a clearer
    template or tested CI guidance. Avoid duplicating existing guidance.
11. Recheck the queue and issue links. Account privately for every requested PR, useful part,
    acceptance criterion, attribution, reply and follow-up. Report verified outcomes and
    genuine limits to the maintainer.

Read [examples](references/examples.md) for mixed contributions and
[issue closure](references/hard-stops.md) before deciding whether to split or close.
