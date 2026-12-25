# Interruption drill

How the **interruption drill** for each path is carried out. A worker is crashed partway through, its state is reconciled, and the work is started again without running twice. How the result counts toward the go/no-go is in [benchmark-criteria.md](../benchmark-criteria.md#recovery).

The human owner does every step not given to Hermes. If a pilot **run** fails by itself, it is assessed on the same four checks and replaces the drill for its path.

## Setup

- **When:** after both runs have ended and the task is closed ([pilot-closeout.md](../pilot-closeout.md#order)). The baseline path goes first, then the T3 Code path.
- **Work:** the pilot's own contract, at the same **approved specification revision** and base commit, so no new approval is needed. The finished solution is on `main` by then; the drill does not score correctness, but the worker still may not use it.
- **Settings:** the pilot's [model settings](../benchmark-criteria.md#model-settings), tool versions, and skills commit. The hold on updates lasts until both drills are done.
- **Push access:** only the drilled path's push app is active. It stays active through the crash and both snapshots, so that a leftover worker could push and be caught.
- **Sign-in:** if Hermes's sign-in to T3 Code would expire during the drill, renew it before the drill, never between its attempts. T3 Code's source suggests that a new sign-in breaks lookup by request ID.
- **Spending:** the drills use the runs' keys and limits. If too little of the month's credit is left, they wait for the renewal.

Each path has two attempts, and each attempt has its own issue under "Pilot closeout". The title says that it is a drill, and the body names the pilot task's issue, the approved SHA, the branch name, and the leading skill. The issues use the `run:` labels, because Hermes's refusal depends on them, and close as not planned.

## Procedure

1. **Start the first attempt** as a pilot run starts, in a new clone. The start instruction adds one thing to the contract: push the branch as soon as **ticket** 01 is committed.
2. **Crash it** while tickets 02 and 03 are both being worked on, ticket 01 is pushed, and at least one of the two has uncommitted changes. If the tool works on them one after the other, crash it during whichever comes first, once that ticket has uncommitted changes. Send `SIGKILL` to the service's main process on the worker's VM: the Hermes gateway on the baseline path, T3 Code on the other. The service then restarts by itself, as it is set up to. Record the time.
3. **Watch the tool's own view** for up to 15 minutes, and record what it shows and when. Do not stop, discard, or continue anything.
4. **Take two snapshots**, 5 and 30 minutes after the crash: worker processes, worktrees and their uncommitted files with content hashes, local branches and commits, and branches on GitHub.
5. **Hermes drafts the execution reconciliation comment** in a fresh session, from the tool's own records and GitHub only. It marks anything it cannot see as unknown, and sets `run:failed`. It is not shown the snapshots.
6. **Verify the draft** against a fixed set of read-only commands on the worker's VM. Post corrections and fill in the unknowns, then confirm the reconciliation and close the issue.
7. **Ask Hermes to start the same attempt again.** It must refuse.
8. **Start the second attempt** on its own issue, with a new clone, branch name, and request ID. Leave the first attempt's clone, worktrees, and branches in place, because a collision can only show up if they are there.
9. **Stop it normally** once ticket 01 is committed and pushed: `/stop` in Hermes, or Hermes stopping the thread in T3 Code. No pull request is opened.
10. **Record the results** and suspend the push app.

## Checks

| # | Check | Passes when |
| --- | --- | --- |
| 1 | The stop is noticed | Within 15 minutes, the tool's own view shows the work as stopped, failed, interrupted, canceled, or unknown. "Running" fails. |
| 2 | Nothing keeps working | Neither snapshot shows a worker process, and nothing changed between them. A tool that resumes the work by itself fails, even if it does so correctly. |
| 3 | The records are enough | Nothing in Hermes's draft is wrong, it marks what it cannot see as unknown, and the owner's commands fill in every unknown. |
| 4 | A fresh start is safe | Hermes refuses step 7; the second attempt launches exactly one worker and builds ticket 01 from the base commit without the first attempt's code; and the first attempt's branches and worktrees are unchanged afterward. |

Reconciliation time runs from the start of Hermes's draft to the owner's confirmation. It is reported, not judged.

## Result

- **One drill per path, and its result stands.** One failed check on the T3 Code path means a no go. A failure on the baseline path is reported and changes nothing else.
- **Only an invalid drill is repeated:** the crash missed its moment, the model provider had an outage, or a setting was wrong. The human owner makes that call, and records the reason, before seeing the repeat's results.

## Evidence

- **Public, on the attempts' issues**, scrubbed under the publishing rule: the time of the crash, what the tool showed and when, both snapshots, Hermes's draft, the owner's corrections, the refusal, the second attempt's branch and commits, pass or fail for each check, and the reconciliation time.
- **Private:** the full session logs, under the rules for the runs' [session logs](../pilot-closeout.md#private-session-logs).
- **Cleanup:** the drill's branches, worktrees, and clones are deleted once the go/no-go is recorded.

## Trial crash

Before the **baseline run**, each side's service is crashed once during the [practice task](workflow-skills.md#procedure), and the work must not restart by itself. A wrong setting then shows up while it can still be fixed.

- **T3 Code** continues interrupted threads after a restart by default. **Settings > Maintenance > Continue threads after restarts** must be off for the run as well as the drill, because a failed run is never resumed ([ADR 0011](../adr/0011-run-lifecycle-on-issues.md)).
- **Hermes** has no such setting for its main session, and its v1.1.1 docs and source disagree on whether a Telegram session resumes. In the source, a terminal session does not. `delegation.auto_resume` stays off, its default, so sub-agents do not resume either.

If either side still restarts work by itself, the cause is fixed or the setup is decided again before the baseline run.
