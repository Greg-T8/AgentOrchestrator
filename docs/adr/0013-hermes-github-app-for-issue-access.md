# Hermes reaches issues through its own GitHub App

Hermes acts on this repository's issues as a private GitHub App owned by the human owner, installed only on `Greg-T8/AgentOrchestrator` with Issues read/write and the mandatory Metadata read. It uses the `gh` CLI through its bundled `github` skill, from a dedicated profile with no personal memory. This gives Hermes the separate identity that [ADR 0011](0011-run-lifecycle-on-issues.md) requires, with short-lived tokens and no push access here.

The app's private key never expires, so a separate OS user on the Hermes VM holds it. One `sudo` rule lets Hermes's OS user run only the script that mints a 1-hour installation token. A wrapper passes that token to each `gh` call without printing it, and no `gh` login is stored.

## Considered Options

- **Machine account**: rejected because GitHub lists fine-grained tokens as unsupported for collaborators, which leaves a broad classic token, and a collaborator on a personal repository always has push access.
- **GitHub MCP server**: rejected because it adds a second integration, while the Hermes documentation names the `gh` skill as its GitHub integration.
- **Webhooks**: rejected because the human owner starts each run, so nothing needs to trigger Hermes, and a webhook needs a public endpoint.
- **Private key in the profile's directory**: rejected because every profile under the same OS user could read a permanent key.

## Consequences

- Setup first confirms that Hermes's OS user has no general `sudo` rights. If it has, the key is not protected.
- The `azure-iac` specialist profile must never run as an OS user that can call the token script or read its tokens. It runs no tasks until a test from inside it shows that minting a token, reading the key, and finding a cached token all fail.
- Issues write covers the endpoints that edit and delete comments, and GitHub documents no limit to the app's own. An approval therefore counts only if it has never been edited.
- Only comments from `Greg-T8` carry instructions, because anyone can comment on a public repository. The wrapper applies this filter and the approval check, but an agent that calls `gh` directly could bypass them: they are guardrails, not locks.
- On a suspected leak, the human owner suspends the installation in GitHub's web interface, which needs no access to the VM. If the key is compromised, it is replaced and the old one deleted before unsuspending. Suspension is tested once before the first run, keys are not rotated on a schedule, and the app and key are deleted once both the trial and the Azure **canary task** have ended, because the specialist's isolation test needs a real key to test against ([ADR 0015](0015-separate-os-user-for-the-azure-specialist.md)).
- Pushing code to another repository is outside this credential. The baseline run uses a second app for it ([ADR 0018](0018-second-github-app-for-baseline-pushes.md)).
