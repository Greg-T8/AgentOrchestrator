# What a Hermes profile isolates, and how to create a fresh one

Research for issue #4. Checked on 2026-12-22 against Hermes Agent **v0.23.3** (installed on the Hermes VM) and **v1.0.8** (the latest stable release, published 2026-12-20). Daily canary builds after v1.0.8 were not reviewed.

**Answer in brief:** a profile is a separate `HERMES_HOME` directory. It separates Hermes's own state: configuration, `.env`, `SOUL.md`, memory, sessions, skills, cron, logs, and gateway state. It does **not** separate the operating-system `HOME`, the OS user, or the filesystem. By default, tool subprocesses keep the real `HOME`, so CLI logins such as `az`, `gh`, `git`, and `ssh` are shared across profiles. A new profile also reads the default profile's model logins (`auth.json`) unless you opt out, and `--no-credentials` still leaves the default profile's logins readable as a fallback. Hermes's own security policy says that profiles under one OS user share one trust envelope, and that the only real boundary is OS-level isolation: a separate OS user, a container, or a whole-process sandbox. This behavior is the same in v0.23.3 and v1.0.8.

## Sources

| Short name | Source |
|---|---|
| Docs v0.23.3 | `website/docs/user-guide/profiles.md` at tag `v0.23.3`, [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/website/docs/user-guide/profiles.md) |
| Docs v1.0.8 | `apps/docs/content/en/user-guide/profiles.md` at tag `v1.0.8` ([link](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/profiles.md)); live copy at <https://hermes-agent.nousresearch.com/docs/user-guide/profiles>, which now redirects to `hermesagent.com` |
| SECURITY.md | [`SECURITY.md`](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/SECURITY.md), identical in both tags |
| CLI source | `hermes_cli/subcommands/profile.py`, `profile_cmd.py`, `profile_provision.py`, `profiles.py`, `profiles_initialization.py`, `config_defaults.py`; `hermes_constants.py`; `tools/environments/local_env_policy.py` (v0.23.3) and `terminal_backends/local_env_policy.py` (v1.0.8) |
| VM help | `hermes profile list`, `hermes profile --help`, and `hermes profile create --help` run read-only on the Hermes VM |

## What a profile isolates

A profile is a separate Hermes home directory: the default profile is `~/.hermes`, and named profiles are `~/.hermes/profiles/<name>/`. The wrapper alias sets `HERMES_HOME` before launching Hermes, and all Hermes state resolves through `get_hermes_home()`. [Docs v0.23.3, "How it works"]

| Item | Per profile? | Notes |
|---|---|---|
| `config.yaml` (model, provider, toolsets, `terminal.*`) | Yes | Tool selection lives here, so a profile can enable a different set of tools. |
| `.env` (API keys, bot tokens) | Yes | A fresh profile gets a placeholder `.env` (mode 600), so it "owns a credentials file from day one" instead of silently reading keys from the shell. [CLI source, `profiles_initialization.py`] By default, though, `create` copies the launch profile's provider and tool keys into it (see below). |
| `SOUL.md` | Yes | A fresh profile is seeded with the bundled default `SOUL.md`, not the source profile's. [CLI source, `profiles_initialization.py`] |
| `memories/MEMORY.md`, `memories/USER.md` | Yes | These are copied only by `--clone`, `--clone-from`, or `--clone-all`. "The agent never falls back to another profile's memory when they are absent." [Docs v0.23.3] |
| Sessions, `state.db` | Yes | These are never cloned. |
| Skills | Yes (directory) | A fresh profile gets the bundled skills. `--no-skills` leaves it empty and opts it out of `hermes update` skill sync. |
| Plugins (`plugins/`) | Yes (directory) | Plugin Python dependencies live in the shared install environment. |
| Cron jobs, logs, gateway state, PID | Yes | |
| Model logins (`auth.json`) | **Shared by default** | See "Credentials" below. |
| Messaging channels (bot tokens, allowlists) | Yes | These are never cloned unless you pass `--clone-channels`. |
| Working directory (`terminal.cwd`) | Per profile setting, **not a boundary** | "A profile does not stop it from accessing folders outside the profile directory." [Docs v0.23.3, "Profiles vs workspaces vs sandboxing"] |
| OS `HOME` for tool subprocesses | **Shared by default** | See "`HOME` and `terminal.home_mode`" below. |
| OS user and filesystem access | **Shared** | "On the default `local` terminal backend, the agent still has the same filesystem access as your user account." [Docs v0.23.3] |

### Shared with the default profile and the host

- The Hermes code and its Python environment. `hermes update` runs once for all profiles and syncs new bundled skills to every profile. [Docs v0.23.3, "Updating"]
- The default profile's `auth.json` model logins, unless you opt out at creation (see below).
- Single-use OAuth logins (Anthropic, OpenAI Codex, and xAI; v1.0.8 adds Nous Portal). These are always read from the root `~/.hermes/auth.json`, even with `--isolated-auth`, until you run `hermes -p <name> auth add <provider>` inside the profile. [Docs, "OAuth logins are shared, not copied"]
- The real OS `HOME`, and with it every CLI login stored under `~`.
- The OS user's whole filesystem, including sibling profiles' files. "Every profile under one OS user is inside the same trust envelope: an authorized dashboard/`serve` caller, and the agent itself, can reach any sibling profile's files." [SECURITY.md §2.6 rule 4]

## Credentials

Three separate mechanisms apply:

1. **Model logins (`auth.json`).** "A profile without one reads the default root's" through a fallback in `hermes_cli.auth`. [CLI source, `profile_provision.py` module docstring]
   - Default `create`: the new profile shares the root `auth.json`.
   - `--isolated-auth`: copies `auth.json` once, but single-use OAuth logins are stripped from the copy and still read from root.
   - `--no-credentials`: "Copy no API keys, logins or model from the launch profile … The default profile's logins stay readable for any provider the new profile has not signed in to." [VM help and CLI source, both versions]

   So **no create flag fully cuts a profile off from the default profile's logins**. The fallback works on file paths inside one OS user's account.
2. **API keys in `.env`.** Without a clone flag, `create` mirrors the launch profile's `.env`, minus messaging-channel keys, and inherits its model. `--no-credentials` skips this. `--no-credentials` cannot be combined with `--clone`, `--clone-from`, or `--clone-all`: "a clone copies the source's keys". [CLI source, `profile_cmd.py`]
3. **Environment of tool subprocesses.** Hermes strips Hermes-managed secrets from the environment it passes to shell, MCP, cron, and code-execution children. The stripped names are provider API keys, gateway and relay tokens, `GH_TOKEN`, and similar. "This reduces casual exfiltration. It is not containment." [SECURITY.md §2.3] The blocklist covers Hermes's own credentials only; general toolchain credentials stay inheritable on purpose. The source comment explains: "The general AWS chain stays inheritable on purpose — the local terminal is the user's trusted operator shell." [CLI source, `local_env_policy.py`] No `ARM_*` or Azure CLI variables are on the blocklist in either version; the only Azure entry is `AZURE_ANTHROPIC_KEY` in v1.0.8. A terminal session also builds its environment from a login shell that sources `~/.profile`, `~/.bash_profile`, and `~/.bashrc` (`terminal.shell_init_files` and `auto_source_bashrc`), so variables exported there reach tools too. [CLI source, `config_defaults.py`]

## `HOME` and `terminal.home_mode`

`terminal.home_mode` defaults to `auto`. [CLI source, `config_defaults.py`; `get_subprocess_home()` in `hermes_constants.py`]

| Mode | Subprocess `HOME` |
|---|---|
| `auto` (default) | Host installs keep the real OS-user `HOME`. Container backends use `{HERMES_HOME}/home`. |
| `real` | Always the real `HOME`. |
| `profile` | Always `{HERMES_HOME}/home`. `create` already makes this `home/` directory. |

The docs state the tradeoff directly: "On host installs, Hermes keeps it as the real user home by default so tools like `git`, `ssh`, `gh`, `az`, `npm`, Claude Code, and Codex find the same credentials they use in your normal shell. … host profiles share normal user-level CLI state by default. If you need separate CLI identities per profile, set `terminal.home_mode: profile`." [Docs v0.23.3, "How it works"]

Even with `home_mode: profile`, Hermes sets `HERMES_REAL_HOME` in the subprocess environment so that "scripts can still find the actual account home". The process still runs as the same OS user with the same filesystem permissions. `home_mode: profile` therefore makes sure that `az` and similar CLIs do not find the operator's login **by default**, but it does not prevent the agent from reading `$HERMES_REAL_HOME/.azure` when it chooses to.

## Security boundary

Hermes's security policy settles the question of whether a profile can serve as a security boundary:

- "The only security boundary against an adversarial LLM is the operating system. Nothing inside the agent process constitutes containment." [SECURITY.md §2.2]
- "Profiles are not tenants. … Isolating users from each other requires separate OS users or containers." [SECURITY.md §2.6 rule 4]
- Reaching a sibling profile's files is listed as out of scope, not as a vulnerability. [SECURITY.md §3.2]
- There are two supported isolation postures:
  - **Terminal-backend isolation** (container, remote, or cloud sandbox backend). This confines shell and file tools but not code execution, MCP subprocesses, plugins, or hooks.
  - **Whole-process wrapping** (Hermes's Docker image and Compose setup, or NVIDIA OpenShell). This confines everything the agent does.

  [SECURITY.md §2.2]

This agrees with ADR 0003 and the glossary's "**Specialist profile** … is not itself a security boundary."

## Supported syntax for a fresh profile

To create a profile that copies no identity, no memory, and no credentials, use the following command. It is valid in both v0.23.3 and v1.0.8, and the VM help confirms the flags.

```bash
hermes profile create azure-iac --no-credentials --description "Azure and Terraform infrastructure-as-code specialist"
```

The result is:

- The bundled default `SOUL.md`, not the default profile's.
- No `MEMORY.md` or `USER.md`, an empty `sessions/` directory, and an empty `cron/` directory.
- A placeholder `.env`, with no API keys and no model copied.
- The bundled skills. Add `--no-skills` for an empty skill set that is curated by hand. The v1.0.8 docs page doesn't mention `--no-skills`, but the flag is still present in v1.0.8's CLI source.
- A `~/.local/bin/azure-iac` wrapper. Add `--no-alias` to skip it.

Then run `azure-iac setup` to give the profile its own model key.

Do not use `--clone`, `--clone-from`, or `--clone-all`: these copy `SOUL.md`, `MEMORY.md`, `USER.md`, `.env`, and skills from the source profile.

The steps that remain, and that no create flag can do, are:

- Set `terminal.home_mode: profile` in the profile's `config.yaml`, so that CLIs don't find the operator's `~/.azure` and similar directories by default.
- Remember that the default profile's `auth.json` logins stay readable through the fallback for any provider the profile has not signed in to itself.
- Remember that the profile still runs as the same OS user.

When a gateway is running for the current profile, `profile create` sends the request to that gateway, which creates the profile. [Docs v0.23.3, "Blank profile"]

## Differences between v0.23.3 and v1.0.8

Nothing that bears on isolation changed:

- The docs now call a profile an "agent" ("Agents: Running Multiple Agents"). The CLI is still `hermes profile …`, and the directories are still `~/.hermes/profiles/<name>/`.
- The `--isolated-auth` help text gained an exception: a single-use OAuth provider whose copied `auth.json` kept another credential, such as a stored API key or, for Nous, an agent key, uses that credential instead of the root login. v1.0.8 also adds Nous Portal to the list of shared single-use OAuth logins, and notes that "a key in the agent's `.env` does not shadow the root login."
- v1.0.8 adds a note that a single host gateway serves every agent. A separate gateway for each agent is meant only for a fleet split across UNIX users, and installing one needs `--force`.
- Several code files moved. For example, the terminal environment policy moved from `tools/environments/local_env_policy.py` to `terminal_backends/local_env_policy.py`. The `home_mode` logic, the profile directory layout, the clone file lists, and `SECURITY.md` are unchanged.

## Evidence from the VM (scrubbed)

- `hermes profile list` shows one profile, `default`, with its gateway running and no other profiles.
- The `create --help` text matches the v0.23.3 source word for word, including the `--isolated-auth` wording before the v1.0.8 change. This is consistent with v0.23.3 being installed. `hermes --version` was outside the permitted commands, so the version was not read directly.
- The available subcommands are `list`, `use`, `create`, `delete`, `describe`, `show`, `alias`, `rename`, `purge-identity`, `migrate-identity`, `export`, `import`, `install`, `update`, and `info`.

## Gaps

- Nothing was tested at run time: no profile was created and no `home_mode` was checked on the VM.
- With `home_mode: profile`, it is not confirmed whether the snapshot login shell still sources the real `~/.bashrc` and `~/.profile`. That would carry exported variables such as `ARM_*` into the profile, and it needs a test.
- Not reviewed: whether MCP servers configured for one profile can see another profile's environment under a multiplexed gateway, and the exact `auth.json` fallback lookup in `hermes_cli/auth.py`.
- Canary builds after v1.0.8 were not reviewed.
