# When a split is safe

## Incomplete verification

A new worker path on a single rule passes the usual tests. The old memory estimate
predates that path. Verify what can coexist, exercise the boundary on both sides and
force worker handoff before merge. A separate issue for the memory check would leave
the shipped code exposed. Finish the check and any repair together.

## Independent follow-up

A forward count makes a useful independent check of the packed result. A proposed
shortcut that would skip detailed work remains unproven. Keep detailed analysis.
Link a separate investigation for the shortcut, carrying over its exact comparison
criteria. Narrow the first issue to the measured comparison and the test. Verify
the test landed before closing that issue.

## A closing keyword is a promise

Read the original issue before editing it. Reconcile every requirement with a test,
a measurement or an explicit follow-up. If the incomplete part could make the current
change worse, finish and verify it before merging. If the change already landed,
take the remaining work back immediately, tell the contributor, fix it and verify
the final state. Check other work merged under the same assumption.

Keep earlier evidence when narrowing an issue. Edit the existing status reply if it
would now send someone to do work you took over. Verify links and the live issue
state. A narrower commit title alone does not settle the linked issue.
