# T3 Code runs on its own VM and pushes through its own GitHub App

T3 Code and the coding agent it drives run on a dedicated Linux VM on the existing Proxmox host, as an ordinary OS user, and no login of the human owner's is ever stored there. T3 Code is [not a sandbox](https://github.com/pingdotgg/t3code/blob/v0.1.17/SECURITY.md): an agent with full access can do whatever its OS user can, so the boundary has to be what the machine holds. If the host lacks the capacity for another VM, T3 Code runs as a separate OS user on the Hermes VM instead.

The T3 Code **run** pushes and opens its pull request as a third private GitHub App, installed only on `Greg-T8/NewsAggregator` with Contents write, Pull requests write, and the mandatory Metadata read. Rulesets give each push app its own branches:

| Branches | Who can create, update, or delete them |
| --- | --- |
| `baseline/**` | The baseline app ([ADR 0018](0018-second-github-app-for-baseline-pushes.md)) and the human owner |
| `t3/**` | The T3 Code app and the human owner |
| Every other branch, including `main`, and every tag | The human owner |

Only one push app is active at a time, except while both are tested before the **baseline run**.

## Considered Options

- **The human owner's workstation**: rejected because its administrator account holds GitHub logins that bypass the rulesets, and a limited token for T3 Code would not remove them.
- **The Hermes VM as the first choice**: rejected because a heavy build or a bad install could disrupt Hermes, a snapshot restore would roll back both, and a no-go would leave tools to clean up. A separate VM was rejected for the Azure specialist over its upkeep ([ADR 0015](0015-separate-os-user-for-the-azure-specialist.md)), but T3 Code is a long-running service that holds a push credential and may not outlast the **trial**.
- **Sharing the baseline app**: rejected because the rulesets could not tell the two runs apart, and activating it for T3 Code would also give Hermes push access again.
- **Deploy key**: rejected because it cannot open a pull request and does not expire on its own.
- **No push access, with the human owner pushing the result**: rejected because moving work by hand counts as an **intervention**.
- **Private key in the T3 Code user's own files**: rejected because the key never expires and the agent could copy it.

## Consequences

- The private key is held as in ADR 0013: a separate OS user on the T3 Code VM has it, and one `sudo` rule lets T3 Code's OS user run only the script that mints a 1-hour token. The agent can still read its own token, so the app's permissions, the rulesets, and suspension are the locks.
- T3 Code pushes with Git's own credentials but opens pull requests with a GitHub token, so a Git credential helper and a `gh` wrapper both call the script when a token is needed. No GitHub token or login is saved in T3 Code's settings. If its built-in pull request feature cannot refresh the token, the agent opens the pull request with the `gh` wrapper.
- T3 Code's branch prefix for the project is `t3/`, its default. A branch with any other name is refused.
- GitHub's documentation does not confirm that an app can bypass a ruleset on a personal repository, or that these rulesets stop merges. [A test with a throwaway app and repository](https://github.com/Greg-T8/AgentOrchestrator/issues/24) showed that both work, using the pattern `<prefix>/**/*`. A test of both real apps, each with its own token, is still a **readiness gate** before the baseline run. Pushing to its own branches and opening a pull request must succeed. Pushing to `main`, the other run's branches, any other branch, or a tag must fail, and so must merging into `main`. Pushing and opening a pull request must both fail once the app is suspended. If that test fails, this decision is reopened.
- The human owner suspends the baseline app once the baseline run posts its first **worker result**, unsuspends the T3 Code app as part of starting the T3 Code run, and suspends it once that run posts its first worker result. After that, an app is unsuspended only for its own path's rework, replacement run, or **interruption drill**, and never both at once.
- If its GitHub access fails during the run, T3 Code stops and never falls back to another credential.
- Commits carry the app's bot identity as author, never the human owner's. The app and its key are deleted when the trial ends.
- If the fallback is used, the Azure specialist's isolation test also covers this app's script and key.
- How Hermes reaches the T3 Code VM, and what that VM may reach on the private network, are in [ADR 0020](0020-hermes-drives-t3-code-over-mcp-through-an-ssh-tunnel.md).
