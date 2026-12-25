# Setup order and readiness gates

The order of the work between the end of planning and the first **run**, who does each part, and the **readiness gates** before the **baseline run**, the T3 Code run, and the Azure **canary task**. The steps and their progress are on the linked issues. Decided in [Decide the setup order and readiness checklist](https://github.com/Greg-T8/AgentOrchestrator/issues/31).

## Who does what

- **Claude Code** writes each stage's commands or scripts, says what the result should look like, checks the output, and updates the issue. It holds no login to Proxmox or the VMs.
- **The human owner** runs those steps in their own administrator session. They alone create GitHub Apps, model keys, and rulesets, place private keys, approve sign-ins, post approvals, and judge the gates.
- **Hermes** does not set up its own access. It takes part only in tests that need it as the caller.

Output is scrubbed under the publishing rule in [AGENTS.md](../AGENTS.md) before it reaches an issue.

## Pilot setup

Tracked on [Pilot setup](https://github.com/Greg-T8/AgentOrchestrator/issues/32). Stages whose needs are met can overlap.

| # | Stage | Needs |
| --- | --- | --- |
| 1 | [Upgrade Hermes to v1.1.1](https://github.com/Greg-T8/AgentOrchestrator/issues/33) | None |
| 2 | [Set up the model keys](https://github.com/Greg-T8/AgentOrchestrator/issues/34) | None |
| 3 | [Write the practice task files](https://github.com/Greg-T8/AgentOrchestrator/issues/35) | None |
| 4 | [Set up Hermes as a worker](https://github.com/Greg-T8/AgentOrchestrator/issues/36) | 1, 2 |
| 5 | [Build the T3 Code VM](https://github.com/Greg-T8/AgentOrchestrator/issues/37) | 2 |
| 6 | [Set the branch rulesets and test both push apps](https://github.com/Greg-T8/AgentOrchestrator/issues/38) | 4, 5 |
| 7 | [Connect Hermes to T3 Code](https://github.com/Greg-T8/AgentOrchestrator/issues/39) | 4, 5 |
| 8 | [Carry out the practice task](https://github.com/Greg-T8/AgentOrchestrator/issues/40) | 3, 6, 7 |
| 9 | [Ready the pilot](https://github.com/Greg-T8/AgentOrchestrator/issues/41) | 8 |

- **The upgrade comes before any other work on the Hermes VM**, because its only rollback is a snapshot of the whole VM.
- **The push test comes before the practice task**, because it is cheap and could reopen [ADR 0019](adr/0019-t3-code-vm-with-its-own-push-app.md).
- **Updates are held** until both **interruption drills** are done: Hermes and its plugins from stage 1, and Claude Code, T3 Code, and the skills from the start of stage 8.

## Azure specialist setup

Tracked on [Azure specialist setup](https://github.com/Greg-T8/AgentOrchestrator/issues/43). The pilot goes first: nothing for the specialist touches the Hermes VM until [Pilot closeout](https://github.com/Greg-T8/AgentOrchestrator/issues/42) is closed, so that the VM stays unchanged between the runs and the API credit is left to them.

| # | Stage | Needs |
| --- | --- | --- |
| 1 | [Write and release the Azure specialist's skills](https://github.com/Greg-T8/AgentOrchestrator/issues/44) | None |
| 2 | [Draft the Azure canary contract](https://github.com/Greg-T8/AgentOrchestrator/issues/45) | 1 |
| 3 | [Set up the Azure specialist on the Hermes VM](https://github.com/Greg-T8/AgentOrchestrator/issues/46) | 1, Pilot closeout |
| 4 | [Carry out the practice assessment](https://github.com/Greg-T8/AgentOrchestrator/issues/47) | 3 |
| 5 | [Ready the Azure canary](https://github.com/Greg-T8/AgentOrchestrator/issues/48) | 2, 4 |

The specialist's model is chosen in stage 3, from the pilot's real costs and quality. Its key has its own workspace in the same Console organization.

## Readiness gates

The human owner checks each gate just before the activity it guards and confirms it in a comment on that activity's issue. One unmet item stops the start.

### Before the baseline run

- [ ] Stages 1 to 8 are closed.
- [ ] The daily health report arrived the morning after the **practice task**.
- [ ] The benchmark's [list for before the baseline run](benchmark-criteria.md#before-the-baseline-run-starts) is complete.
- [ ] At least $60 of API credit is left.
- [ ] The approval is unedited and names the exact SHA, and both run sub-issues and "Pilot closeout" exist.
- [ ] Versions and the skills commit match those the practice task used.
- [ ] Only the baseline push app is active.

### Before the T3 Code run

- [ ] The baseline run has posted its first **worker result**, or its path has failed twice. Its session log has been copied.
- [ ] Only the T3 Code push app is active.
- [ ] Hermes's sign-in to T3 Code has just been renewed, and one read-only call through the tunnel works.
- [ ] Versions, settings, skill symlinks, and the skills commit are unchanged.
- [ ] Hermes starts from a fresh session, with nothing about the baseline solution in the memory it loads.
- [ ] At least $30 of API credit is left. Otherwise the run waits for the monthly renewal.

### Before the Azure canary

- [ ] "Pilot closeout" is closed.
- [ ] The **operational skill release** is installed read-only, and the **practice assessment** passed on the Hermes, Terraform, release, and model versions now in use.
- [ ] The News Aggregator plan records Terraform and the resource group, the contract's approval is unedited and names the exact SHA, and the model key is limited to $10.
- [ ] The isolation test passed right before the start, with Hermes's GitHub App keys and its T3 Code key and sign-in still in place, so that it tests against real credentials.
