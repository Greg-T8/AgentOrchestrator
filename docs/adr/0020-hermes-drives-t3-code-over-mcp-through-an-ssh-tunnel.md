# Hermes drives T3 Code over MCP through an SSH tunnel

Hermes launches, follows, and stops the T3 Code **run** through T3 Code's MCP endpoint, which it reaches through an SSH tunnel from its own VM. T3 Code listens only on loopback, and Hermes's SSH key can forward that one port and nothing else. This gives Hermes the activity log it needs for **source evidence**, without letting it run commands on the T3 Code VM and without a third-party relay. The working procedure is in [t3-code-handoff.md](../agents/t3-code-handoff.md).

The T3 Code VM cannot open connections to the private network, apart from name lookups and time sync. Inbound, it accepts only SSH from the Hermes VM and the human owner's workstation. The Proxmox firewall enforces this from outside the VM, because T3 Code is not a sandbox and a rule inside the VM could be undone there.

## Considered Options

- **SSH with `t3 thread`**: rejected although it is simpler and needs no OAuth. In v0.1.17 that command line shows messages but not tool calls or exit codes, cannot stop a thread or set its permission mode, and would need a key that runs commands on the VM.
- **MCP over Tailscale HTTPS**: the first alternative if sign-in fails through the tunnel. Not the first choice because it adds software to maintain on both VMs.
- **T3 Connect**: rejected because it routes through the vendor's relay.
- **Hermes answering the worker's questions**: rejected because it would hide what T3 Code can do by itself, and an answer that clarifies the contract is a contract change.
- **Approved list of internet sites**: rejected for the upkeep of a proxy, as in [ADR 0015](0015-separate-os-user-for-the-azure-specialist.md). The contract's network limits are checked afterward in the activity log.

## Consequences

- Hermes signing in to T3 Code, and doing so through a tunnel, is documented by neither project. The connection checks are therefore a **readiness gate** before the **baseline run**. If sign-in fails, this decision is reopened.
- The **approval gate** is a check Hermes performs before launching, not a technical lock.
- Every question or permission prompt goes to the human owner and counts as an **intervention**, even one the contract could have answered.
- The SSH key and sign-in belong to the Hermes profile that handles issues ([ADR 0013](0013-hermes-github-app-for-issue-access.md)). The Azure specialist's isolation test also checks that it can read neither.
