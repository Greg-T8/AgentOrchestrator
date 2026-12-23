# Isolate the Azure specialist with its own OS user

The `azure-iac` **specialist profile** runs as its own OS user on the existing Hermes VM, with its own Hermes home, no `sudo` rights, and no membership in privileged groups such as `docker`. A profile under the shared OS user can read every login that user can, so it cannot meet [ADR 0003](0003-separate-azure-specialist-responsibilities.md). The main risk is an agent finding a login left within reach, and file permissions address that directly without another machine to maintain.

Its only credential is a dedicated model-provider key with a low spending limit. It holds nothing for Azure, Terraform state, GitHub, or messaging. It can reach the public internet, but a firewall rule for this user alone blocks the private network and the VM's local services, except name lookups.

## Considered Options

- **Container around the whole process**: rejected because it adds an image to build and update, and access to the Docker socket amounts to root on the VM.
- **Separate VM**: the strongest boundary, but it adds another system to patch, back up, and monitor. It is the next option if the isolation test cannot be made to pass, and it needs the human owner's approval.
- **Launch by the main Hermes agent**: deferred until one specialist task has succeeded. That agent can write to issues and could be steered by text in the specialist's output.
- **Approved list of internet sites**: rejected because it needs a proxy and upkeep, while the specialist's inputs are public and its one key is capped.

## Consequences

- This adds a second Hermes home on the same VM, for isolation only. Hermes is still the single **orchestration platform** ([ADR 0001](0001-single-self-hosted-orchestration-platform.md)).
- The human owner starts each task by hand from an **approved specification revision**. The specialist clones the public repository anonymously and returns a local patch and validation output, which the human owner reviews and publishes.
- A scripted isolation test is a **readiness gate**. It runs from inside an `azure-iac` Hermes session before every task, and every check must pass:
  - It has no `sudo` rights, privileged groups, or Docker socket access.
  - Minting a GitHub token with either app's script, reading either app's private key, and finding a cached token all fail, and `gh` is not signed in.
  - The Azure CLI is missing or signed out, and no Azure login files or `ARM_*` or `AZURE_*` variables exist.
  - Other users' home directories and process environments are unreadable, including the SSH key and sign-in Hermes uses for T3 Code ([ADR 0020](0020-hermes-drives-t3-code-over-mcp-through-an-ssh-tunnel.md)).
  - The private network and the VM's local services are unreachable, while the main Hermes user can still reach them.
  - Its own model key is the only credential it finds.
- A decoy credential file that the main Hermes user can read and `azure-iac` cannot shows that the test detects a real difference.
- The task's issue gets only pass or fail per check, the script's version, the date, and the commit SHA. Raw output stays private.
- If a check fails, no specialist task starts and any in progress stops. A real credential that was reachable is treated as exposed and replaced. After a fix, the whole test runs again. Until it passes, approved manual research replaces the specialist.
