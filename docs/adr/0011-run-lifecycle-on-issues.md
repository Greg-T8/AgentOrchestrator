# Run lifecycle on issues

A delegated task's issue links to its task handoff contract, a file in `docs/specs/`, and approval is a comment from `Greg-T8` naming the full commit SHA of the approved specification revision. The human owner starts each run, each pilot run is a sub-issue of the task issue, and failed runs are replaced rather than resumed. This ties every run to one exact revision and keeps the baseline run and the T3 Code run separately measurable. The working procedure is in [issue-tracker.md](../agents/issue-tracker.md#execution-tasks).

## Considered Options

- **Contract in the issue body**: rejected because body edits have no revision ID that an approval can cite.
- **Label as the approval**: rejected because a label does not say which revision it covers and stays in place when the contract changes. The `approved` label is only a view of the comment.
- **Hermes picking up approved issues by itself**: deferred until after the pilot. It needs protection against duplicate dispatch, and approval alone does not say which run to start.
- **Both pilot runs on the task issue**: rejected because one stage marker cannot describe two runs, and their evidence would mix.
- **Resuming a failed run**: rejected because it risks two workers on one task and blurs the time, cost, and recovery measurements.

## Consequences

- Hermes acts on GitHub under its own identity, so that its actions are distinguishable from the human owner's.
- The approval check is one Hermes performs, not a technical lock. A separate identity makes a breach visible but does not prevent it.
- A contract edit made after one pilot run has finished means both runs are redone.
