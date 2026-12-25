# Pilot closeout

What happens after both **orchestration pilot** **runs** have ended: which run is kept, what the **pilot report** contains, what goes to the **application delivery plan**, and when the pilot is finished. How the runs are scored is in [benchmark-criteria.md](benchmark-criteria.md); how each run ends is in [issue-tracker.md](agents/issue-tracker.md#closing).

## Order

1. Both runs end. The human owner chooses the kept run, closes the task with a comment naming it, and merges its pull request.
2. The **interruption drills** are carried out, as [interruption-drill.md](agents/interruption-drill.md) describes.
3. The verdict is written from the frozen criteria, before any lessons, so that the lessons cannot influence it.
4. The retrospective is written, and each finding gets an outcome.
5. The report is published, and the handoff is merged.
6. The human owner closes the closeout issue.

## Kept run

The choice rests on the code alone and is made before the verdict is written. A go for T3 Code is not a reason to keep its code, nor a no go a reason to drop it.

- **One run accepted:** it is kept.
- **Both accepted:** compare them in this order and stop at the first difference:
  1. Fewer blocking findings in the first worker result
  2. More acceptance criteria passed in the first worker result
  3. The human owner's judgment of which is easier to build on, with a one-line reason
- **Neither accepted:** nothing is merged or handed off.

Code from the two runs is never mixed. A good idea in the other run becomes a follow-up issue.

## Private session logs

The posted **source evidence** leaves out what the retrospective looks for, such as wasted searches and expensive tool calls, so the retrospective also reads each run's full session log.

- The human owner copies the log to a private folder on the workstation when the run posts its first **worker result**, and again after each rework round. For the T3 Code run, that is the private capture described in [t3-code-handoff.md](agents/t3-code-handoff.md#evidence).
- The logs are never published. The report states scrubbed findings only.
- They are kept until the closeout issue is closed; the human owner then decides whether to delete them.

## Pilot report

One file, `docs/specs/monitoring-profile-loader/report.md`, beside the contract. Claude Code drafts it with the human owner, who approves it before it is pushed. Its sections, in order:

| Section | Contents |
| --- | --- |
| Summary | The verdict, the kept run, and the main lessons, in a few sentences |
| Scores and limits | Every measure in the benchmark criteria for both runs, each limit as met or not met, and any failed or invalid run |
| Go/no-go | The verdict under the go rule, or an override and its reason |
| Kept run | Which run, and which comparison decided it |
| Orchestration lessons | What worked, what did not, and what to change in the contract, approvals, run lifecycle, reporting, and benchmark, with the known limits in [ADR 0016](adr/0016-one-run-each-benchmark-with-fixed-margins.md) |
| Environment improvements | Findings from the `retro` skill, run once over both runs |
| Evidence | Links to the task, runs, pull requests, reviews, and drills |

- The scores and the verdict rest only on evidence posted or quoted on the runs' issues.
- Each finding cites its evidence. One that rests on a private log says "from the private session log".
- Each finding ends in one outcome: a follow-up issue in the repository it affects, no action with a reason, or already fixed.

A short ADR records the go/no-go decision and links to the report, because the decision outlasts the pilot.

## Handoff to application delivery

The kept run's merge adds the code but not the documentation, because its contract does not allow changes to existing documents. One further pull request in `Greg-T8/NewsAggregator`, written in Claude Code and merged by the human owner, covers the rest:

- **Implementation Plan:** a note in section 2.6 and in the progress tracker saying what the Monitoring Profile loader does and what is still missing: the Azure Table Storage row source, seeding, dependency injection setup, and settings beyond the eight. It links to the contract and the report. Phase 1 stays unchecked.
- **Design Plan, only where needed:** behavior rules settled in the contract that the plan lacks or contradicts. That repository treats the Design Plan as authoritative, so a later agent would otherwise follow it over the loader.

Known problems and non-blocking review findings in the kept code become issues in that repository.

## Finish line

A "Pilot closeout" issue in this repository carries this checklist. It is created before the **baseline run** starts, and only the human owner closes it. Follow-up issues have to exist, not be finished.

- [ ] Both runs have ended, and the task is closed with a comment naming the kept run.
- [ ] The kept pull request is merged. The other is closed unmerged with a link to the report, and its branch stays as evidence.
- [ ] Both interruption drills are done, and the results of the [connection checks](agents/t3-code-handoff.md#connection-checks) are recorded.
- [ ] The report is published with its verdict, and the go/no-go ADR is committed.
- [ ] The handoff pull request is merged, and every finding has its outcome.
- [ ] The drills' branches, worktrees, and clones are deleted.
- [ ] The setup is back to normal: both push apps suspended, Hermes's built-in skills back on, and the hold on updates lifted. Hermes's GitHub App keys and its T3 Code key and sign-in stay until the Azure **canary task** ends ([setup-order.md](setup-order.md#before-the-azure-canary)).

If neither run is accepted, the task closes as [issue-tracker.md](agents/issue-tracker.md#closing) describes, both pull requests are closed unmerged, and there is no handoff. The report, the verdict, and the outcome of every finding are still required.
