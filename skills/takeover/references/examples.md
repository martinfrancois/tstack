# Mixed contributions

## A speed claim lacks evidence

The author supplies a comparison but omits timing. Run both variants on identical
inputs and check which branch ran. A tied result can still leave an independent
oracle or a reproducible finding that saves a future contributor the same experiment.
Keep it only if the submission supplied that work. Title the commit for the test or
measurement and describe the tied result.

## A reply after narrowing scope

After the required attribution, use the actual login and commit URL in this shape.

```md
> @author Thank you for checking the boundary cases. I landed your test in [short hash](commit-url).
> The two schedules were within run-to-run variation on the clips I measured, so I kept the
> current schedule. Next time please use the [PR template](template-url) and include the commands.
```

Mention only gaps you saw. If the author already claimed the issue, skip the claim reminder.
