# Pilot in the public News Aggregator repository

The orchestration pilot runs in the News Aggregator's own repository, `Greg-T8/NewsAggregator`, which is public from its first push and MIT licensed. The accepted run then becomes the application's first working code, added to an empty solution that is in place before either run, so the handoff to application delivery is a merge and a small update to the application's plans ([pilot-closeout.md](../pilot-closeout.md#handoff-to-application-delivery)), and anyone can check the result against its public task handoff contract. The repository has no commits yet, so publishing it exposes no old history.

## Considered Options

- **A separate pilot-only repository**: rejected because accepted code would have to be moved afterward, and the copied plans could drift from the originals.
- **A folder in this repository**: rejected because it mixes application code into the trial, against [ADR 0002](0002-keep-application-delivery-outside-the-orchestration-guide.md).
- **A private repository, or private until the pilot ends**: rejected because public evidence would point to code nobody else can open, and going public later means reviewing the history of every run, including failed ones.
- **Withholding the first run until both have finished**: rejected because the first result could not be reviewed on its issue as [ADR 0011](0011-run-lifecycle-on-issues.md) describes.

## Consequences

- Each run pushes its own branch and ends as a pull request. Only the human owner can update `main`, and merges only the run that is kept.
- The runs are kept apart by a contract rule, checked in each run's tool log, not by a technical barrier: the second worker could read the first one's public branch.
- The publishing rule applies in both repositories and covers what workers write. Azure tenant and subscription IDs stay in an untracked local file.
- The local agent-orchestration skill is not published, because a worker following it would add a second orchestration tool to the comparison.
