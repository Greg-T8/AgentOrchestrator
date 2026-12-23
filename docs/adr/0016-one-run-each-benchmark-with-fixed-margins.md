# One run each, judged by margins fixed in advance

The T3 Code go/no-go rests on one baseline run and one T3 Code run, judged by the margins and limits in [benchmark-criteria.md](../benchmark-criteria.md), which freeze when the baseline run starts. One run per path cannot separate a small difference from chance, so T3 Code has to win clearly on interventions or execution visibility, the reasons for adding it, and a near miss is a no go. Fixing the rule first keeps the results from shaping it.

## Considered Options

- **Several runs per path**: rejected because each one costs the human owner's time and a full review, which is too much for one bounded task.
- **A weighted total score**: rejected because it would let speed or cost make up for worse oversight.
- **Letting better time, cost, or correctness earn a go**: rejected because those are not why the layer would be added.
- **Each side using its usual model**: kept only as a fallback, because differences in time, cost, and correctness could then come from the model.
- **Interrupting a pilot run to test recovery**: rejected because it would spoil that run's other measurements. A separate interruption drill is used instead.

## Consequences

- If the baseline needs at most one intervention, T3 Code can qualify only through visibility.
- The baseline run goes first, because Hermes also hands off the T3 Code run and must not see its solution beforehand. The human owner knows the task better by the second run, which may favor T3 Code; the write-up states this as a known limit.
- The 1.5 times limits on working time and cost are judgments, not derived from data.
