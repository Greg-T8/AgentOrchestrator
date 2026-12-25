# T3 Code handoff

How Hermes hands the approved task to T3 Code, follows the **run**, and collects its **source evidence**. The reasons are in [ADR 0020](../adr/0020-hermes-drives-t3-code-over-mcp-through-an-ssh-tunnel.md); the run's stages and labels are in [issue-tracker.md](issue-tracker.md#execution-tasks).

## Connection

- Hermes opens an SSH tunnel to the T3 Code VM and uses T3 Code's MCP endpoint through it. T3 Code listens only on loopback, and T3 Connect is off.
- Hermes's SSH key can only forward T3 Code's port. The key and the MCP sign-in belong to the dedicated profile that handles issues.
- The human owner approves the sign-in, capped at the run's permission mode, and renews it just before the T3 Code run because it lasts 30 days.
- Hermes's per-tool rules deny every T3 Code tool that this handoff does not need. The T3 Code VM is never added as a Hermes named SSH machine, which would give Hermes a shell there.
- The human owner opens the T3 Code interface through a tunnel from the workstation.

| Direction | Allowed | Blocked |
| --- | --- | --- |
| Out from the T3 Code VM | The public internet, name lookups, and time sync | Everything else on the private network |
| In to the T3 Code VM | SSH from the Hermes VM and the human owner's workstation | Everything else |

## Permission mode

The run uses **Auto**. If the **practice task** shows that Auto blocks builds, tests, Git, or sub-agents, the human owner may move the run and the sign-in cap to Full access before the **baseline run**. The mode is recorded in [benchmark-criteria.md](../benchmark-criteria.md) and never changes during a run.

## Restarts

T3 Code's **Continue threads after restarts** setting is off. It is on by default and would continue an interrupted run by itself, but a failed run is never resumed ([ADR 0011](../adr/0011-run-lifecycle-on-issues.md)). If the service or the VM restarts during the run, the run ends there: it has failed, or is invalid if something outside the T3 Code path caused the restart ([failed and invalid runs](../benchmark-criteria.md#failed-and-invalid-runs)).

## Handoff

1. **The human owner starts the run**: makes the fresh clone the contract requires, registers it as a T3 Code project with automatic worktree cleanup off, switches the push apps, and posts the start instruction on the run's issue.
2. **Hermes checks** that an unedited `Approve <full SHA>` comment from `Greg-T8` matches the run's SHA, that the run is labeled `run:ready`, and that no request ID or thread is recorded on its issue. If any check fails, it refuses and says why.
3. **Hermes posts a request ID** on the run's issue, for use as T3 Code's `clientRequestId`.
4. **Hermes launches one thread** in a new worktree from the contract's base commit, on a `t3/` branch, with the model and reasoning effort set explicitly. The message begins with `$implement-spec`, or `$implement` if the runs have switched, because that skill starts only from a user message and `$` is how T3 Code calls one. It names no other skill with `$`, because T3 Code starts only the last one natively. The rest holds only links to the contract at the approved SHA and to the run's issue, the branch prefix, and a note that Hermes reports for the worker.
5. **Hermes posts the thread ID** and changes the label to `run:active`.

If the launch reply is lost, Hermes looks the thread up by its request ID and never launches again. An empty result can mean the launch is still in progress, so Hermes then stops and tells the human owner on Telegram.

## During the run

- **Watching**: Hermes stays in the session that launched the run and waits with `t3_thread_wait`. It reads the activity log only when the status changes or a **ticket** finishes, because its own tokens count toward the run's cost.
- **Progress**: it comments on the run's issue as each ticket finishes.
- **Questions and permission prompts**: Hermes never answers or approves them. It sends them to the human owner on Telegram and logs the **intervention**. The human owner replies in the T3 Code interface.
- **Stopping**: Hermes stops the thread only if the human owner says so, the run reaches the contract's working time limit, or it sees an exposed credential or an action outside the contract's scope. It then captures the evidence, reports the state, and sets `run:failed`. It never restarts or resends anything.
- **Lost connection**: the run continues without Hermes, which reconnects to the same thread by its ID. After 15 minutes without a connection, it tells the human owner on Telegram. A repair by the human owner is an intervention.

## Evidence

Hermes captures the evidence as soon as the thread finishes, fails, or is stopped, before it posts the **worker result** or changes the label, and again after each rework round.

- **Private, on the Hermes VM**: thread details, run records, every message, and the full activity log, paged to the end with the item count recorded. It is kept until the pilot closeout, because the retrospective reads it ([pilot-closeout.md](../pilot-closeout.md#private-session-logs)); the human owner then decides whether to delete it.
- **Public, on the run's issue**: the evidence the contract lists, scrubbed under the publishing rule, with the thread ID and the private capture's SHA-256 hash.
- **Code**: the pull request and its head SHA are the record. T3 Code's diffs are not copied.
- **In T3 Code**: the thread and its worktree are kept until the go/no-go is recorded.

T3 Code shortens long command output, so the worker repeats the key test output in its final message. Token counts come from Claude Code's session files on the VM, including those of its sub-agents. The human owner copies them after the worker result is posted and checks them against the Claude Console, as [benchmark-criteria.md](../benchmark-criteria.md#cost) describes.

## Connection checks

The private authenticated integration checks that [ADR 0005](../adr/0005-keep-coding-execution-integration-optional.md) requires. All must pass before the baseline run.

- [ ] **Sign-in works**: Hermes signs in through the tunnel, and T3 Code shows the expected cap.
- [ ] **No sign-in, no access**: a call without a token is refused, and so is one after the sign-in is revoked.
- [ ] **Not exposed**: T3 Code's port cannot be reached directly from the Hermes VM or the workstation, and T3 Connect is off.
- [ ] **The key only forwards**: it cannot open a shell, run a command, or forward another port.
- [ ] **Unneeded tools are denied**: Hermes is refused when it calls a T3 Code tool the handoff does not need.
- [ ] **The firewall holds**: from the T3 Code VM, the Hermes VM, the Proxmox host, and the workstation are unreachable, and the internet works.
- [ ] **The whole path works**: the [practice task](workflow-skills.md#procedure) covers launch, lookup by request ID, and a full evidence capture in its normal run, then a relayed question, a dropped and restored tunnel, and a stop in a second launch.
- [ ] **A crash restarts nothing**: after T3 Code's service is killed while a thread is working, the service comes back, the thread shows as stopped, and no work continues ([trial crash](interruption-drill.md#trial-crash)).
- [ ] **The gate refuses**: Hermes does not launch with a missing, edited, or mismatched approval, or when a request ID or thread is already recorded.

If sign-in does not work through the tunnel, the route is decided again, with Tailscale HTTPS as the first alternative.
