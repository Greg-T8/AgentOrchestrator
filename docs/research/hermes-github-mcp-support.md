# Hermes Agent since v0.23.3: GitHub and MCP support

Research for issue #2. Researched on 2026-12-22 against primary sources only: the Hermes Agent source repository ([NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)), its GitHub releases, and the documentation source in that repository at tag `v1.0.8`. The Hermes docs site ([hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/)) is built from `apps/docs/content/en/` in the same repository. Two T3 Code claims are cited to T3 Code's own repository ([pingdotgg/t3code](https://github.com/pingdotgg/t3code)).

## Question

What changed in Hermes Agent between v0.23.3 and the current release? What does the current release support for working with GitHub issues, and for acting as an MCP client to an external orchestrator such as T3 Code? Which changes could break a scheduled cron job that delivers to Telegram, built-in memory, or profiles?

## Short answer

- **Current stable release: v1.0.8** (published 2026-12-20). Since v0.23.3 (2026-11-20) Hermes shipped v0.23.4, v0.23.5, v0.23.6, v1.0.0 "The Olympus Release" (2026-12-08), and v1.0.1 through v1.0.8. Daily canary pre-releases also exist. v1.0.8 is 17,805 commits ahead of v0.23.3. ([releases](https://github.com/NousResearch/hermes-agent/releases), [compare](https://github.com/NousResearch/hermes-agent/compare/v0.23.3...v1.0.8))
- **No documented breaking change hits the trial's cron-to-Telegram job, built-in memory, or profiles.** The Telegram delivery targets are the same as in v0.23.3, built-in memory (`MEMORY.md` and `USER.md`) works the same way, and the profile layout is unchanged. The changes that matter most are behavior changes: unattended turns now refuse some GitHub writes, two slash commands were renamed, and the docs now say "agent" for what they used to call a "profile".
- **GitHub issues:** Hermes has no native GitHub tool. Its supported route is the bundled `github` skill, which drives the `gh` CLI, and the docs name that skill as the GitHub integration. A GitHub MCP server also works through the generic MCP client. Webhook routes can take GitHub `issues` events and post replies as issue comments.
- **New since v0.23.3 and directly relevant:** a turn Hermes starts by itself (cron, webhook, Kanban wake) now refuses `gh pr merge`, release changes, **`gh api` writes**, and pushes to `main`/`master`. Porcelain commands such as `gh issue comment` and `gh issue create` are not on that list.
- **MCP client to T3 Code:** Hermes can connect as a client to T3 Code's MCP endpoint. Hermes is a full MCP client (stdio and Streamable HTTP, OAuth 2.1 with CIMD or DCR, device-code login, experimental MCP events), and T3 Code publishes an OAuth-protected MCP endpoint for outside agents. The two can also connect the other way: T3 Code can run Hermes as an ACP agent through `hermes acp`. Hermes can also be an MCP server through the `mcp-serve` plugin.

## Version baseline: confirmed v0.23.3

The VM reports "v0.23.3 (2026.9.24)", and those two labels name different releases: tag `v2026.9.24` is the CalVer tag of v0.21.5, the last CalVer tag in the repository. `hermes_cli/version_info.py` falls back to the nearest `vYYYY.M.D` tag, so the date in parentheses is a leftover label.

The installed checkout settles it. On 2026-12-22 the VM's local commit (`caafe5389ae5`) compared as **identical to tag `v0.23.3`** and 33,543 commits ahead of `v2026.9.24`. The installed release is v0.23.3, so this report covers the whole gap to v1.0.8.

## What changed, v0.23.3 to v1.0.8

The patch releases' notes are short on purpose and defer to curated notes. The v1.0.0 notes document everything from v0.23.0 onward, and the v1.1.0 notes, not yet published, will cover v1.0.x. The sections below classify each change by its pull request's merge date and, where it mattered, by checking whether the merge commit is an ancestor of `v0.23.3`.

### Release timeline

| Release | Published | What it adds (from its own notes) |
|---|---|---|
| v0.23.4 | 2026-11-24 | `hermes plugins config`, `hermes gateway migrate --backends`, `skills.index_desc_limit`, Gemini 4 models |
| v0.23.5 | 2026-11-28 | New plugin API surfaces (including cron scheduling), fixes that keep plugin work bound to the right profile after a rename, move, or removal |
| v0.23.6 | 2026-12-02 | Feishu/Lark, QQ Bot, DingTalk, and Weixin move to plugins. ByteRover and RetainDB memory providers removed from core. Cron Inbox in Desktop/Web. `/mute`. Slash-command consolidation |
| v1.0.0 | 2026-12-08 | Redesigned Desktop and Webapp, `/mcp` picker, self-healing MCP connections, unattended-turn write guard, subagent resume, uncapped subagents |
| v1.0.1–v1.0.2 | 2026-12-11 | Unified MCP install, disable, and remove across surfaces. Security fix GHSA-jhq9-2fj9-wjvq (dashboard git review routes). Desktop builds |
| v1.0.3–v1.0.4 | 2026-12-12, 12-14 | Voice features, Windows updater fixes, plugin auto-update on by default, a cross-process lock for config writes |
| v1.0.5–v1.0.7 | 2026-12-16 to 12-18 | `hermes machines`, named SSH machines as agent devices, Hermes Cloud push fixes |
| v1.0.8 | 2026-12-20 | Cron jitter (staggered start times), webhook events batched into one cron run, shell hooks that wake idle sessions |

### Upgrade notes that land after v0.23.3

From the [v1.0.0 "Upgrade notes"](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0), keeping only the items merged after v0.23.3:

- **Slash commands renamed:** `/reload-mcp` and `/reload-skills` are now `/reload mcp` and `/reload skills`. `/loop` absorbs `/heartbeat`. Retired names reply with the new spelling instead of running ([#161323](https://github.com/NousResearch/hermes-agent/pull/161323), merged 2026-11-29). Any skill, runbook, or prompt that types the old names needs updating.
- **ByteRover and RetainDB memory** became Hermes Labs plugins. Existing users are switched over with a one-time notice ([#159622](https://github.com/NousResearch/hermes-agent/pull/159622), 2026-11-28). This does not affect built-in memory.
- **Unattended turns cannot ship code** ([#163453](https://github.com/NousResearch/hermes-agent/pull/163453), [#163680](https://github.com/NousResearch/hermes-agent/pull/163680), [#163681](https://github.com/NousResearch/hermes-agent/pull/163681), 2026-12-03). Details under [GitHub issues](#github-issues).
- **Subagents have no step cap by default.** Set `delegation.max_iterations` to restore one ([#164764](https://github.com/NousResearch/hermes-agent/pull/164764), 2026-12-06).
- **Dashboard and `hermes serve` chats run in the profile's gateway** unless `dashboard.sessions: legacy` is set ([#163897](https://github.com/NousResearch/hermes-agent/pull/163897), 2026-12-04).
- **New installs start Hermes at login.** Existing, CI, Docker, Nix, and non-interactive installs are unchanged ([#165216](https://github.com/NousResearch/hermes-agent/pull/165216), 2026-12-07).
- **Jobs scheduled from a Desktop or Web chat** deliver to the new Inbox ([#158555](https://github.com/NousResearch/hermes-agent/pull/158555), 2026-11-30). Jobs created from the CLI or from Telegram are not affected.

Three other v1.0.0 upgrade notes predate v0.23.3 and should already be in effect: the webhook `X-Webhook-Signature` V1 rejection (#154153), the `SessionDB` removal for plugin authors (#151855), and Yuanbao and the other platforms moving to plugins (#150210 and related).

### Cron job delivering to Telegram

Nothing documented breaks a cron job with `deliver: telegram` (or `telegram:<chat>`):

- The Telegram rows of the delivery-target table in `user-guide/features/cron.md` are identical in v0.23.3 and v1.0.8.
- Reliability fixes landed after v0.23.3: a run that spans a gateway restart now delivers once ([#161780](https://github.com/NousResearch/hermes-agent/pull/161780)), and a briefly locked run ledger no longer skips a due job or books a finished run as failed ([#162116](https://github.com/NousResearch/hermes-agent/pull/162116)). Also, an idle restart no longer loses Telegram messages that had already been delivered ([#163116](https://github.com/NousResearch/hermes-agent/pull/163116)).
- `hermes cron run` changed meaning in the docs. In v0.23.3 it was "Trigger a job on the next scheduler tick". In v1.0.8 it is "Run a job now and print the outcome (`Ran now: succeeded` / `failed`)", so its side effects, including the Telegram delivery, happen immediately. New subcommands: `cancel`, `notepad` (per-job key/value state that persists across runs, for example a last-seen issue number), and `--jitter-seconds` (v1.0.8). The docs also cover `runs` and `incidents`.
- Failed deliveries now open a `delivery_failed` incident listed by `hermes cron incidents`, with an optional `failure_deliver` target.
- One possible interaction: if a cron job's prompt makes Hermes write to GitHub through `gh api`, push to `main`, or merge, that command is now refused under the default `approvals.cron_mode: deny`. A pure health report is unaffected.
- Already true before v0.23.3, and still true: Telegram DM topic delivery and `cron_fresh_thread_per_run`, a per-job `wrap_response`, and Telegram replies longer than 8 messages arriving as one `.md` file.

### Built-in memory

Built-in memory is unchanged in behavior. The only edits to `user-guide/features/memory.md` between the two versions are the profile-to-agent wording and the removal of ByteRover and RetainDB from the list of bundled providers. `hermes memory` still reads: "Built-in memory (MEMORY.md/USER.md) is always active", and only one external provider can be active at a time.

### Profiles (the trial's specialist profiles)

- **Terminology:** the docs now call a profile an "agent", noting that "Agents were called profiles before, which is why the CLI manages them with `hermes profile`." The CLI commands, the `-p` flag, and the `~/.hermes/profiles/<name>/` layout are unchanged. The glossary's **specialist profile** still maps one-to-one to a Hermes profile.
- **One gateway per host** serves every profile, and a named profile is refused a gateway of its own (exit 78) unless forced or `gateway.standalone: true` is set. This predates v0.23.3 ([#118433](https://github.com/NousResearch/hermes-agent/pull/118433), 2026-09-21), so the installed release already has it.
- After v0.23.3: `hermes profile create` goes through the running gateway when one is up. v0.23.5 fixed plugin work staying bound to the right profile after a rename, move, or removal. Multi-profile gateways no longer stall into watchdog restarts ([#162761](https://github.com/NousResearch/hermes-agent/pull/162761)). Default catalog plugins already installed into every profile at v0.23.3 ([#154858](https://github.com/NousResearch/hermes-agent/pull/154858)); since then the Hermes Mobile connector joined that default set and installs once per profile, idle until a phone is paired ([#165323](https://github.com/NousResearch/hermes-agent/pull/165323)).
- Each profile still keeps its own MCP OAuth tokens (`$HERMES_HOME/mcp-tokens/`). Under a multiplexed gateway, an OAuth connection is never shared across profiles.

## GitHub issues

### What the current release supports

| Route | What it is | Status |
|---|---|---|
| Bundled `github` skill | `gh` CLI workflows: auth, issues (create, triage, label, assign, close), PR lifecycle, issue-to-PR delivery, code review, repo management. Falls back to `curl` with `GITHUB_TOKEN` when `gh` is not signed in | Installed by default. Version 2.0.0 in both v0.23.3 and v1.0.8, with no commits since v0.23.3 |
| Generic MCP client with a GitHub MCP server | Any GitHub MCP server, stdio or HTTP, with per-server tool allowlists, for example `include: [list_issues, create_issue, update_issue]` | Works. The docs state that the `gh` skill is "the GitHub integration", because GitHub's hosted MCP requires each client to bring its own OAuth app and rejects generic dynamic client registration |
| Webhook routes | `--events issues` with the `github` signature scheme triggers an agent run, or a cron job, per GitHub event. `deliver: github_comment` posts the reply as an issue or PR comment through `gh` | Works. Needs the webhook platform enabled and an endpoint GitHub can reach. v1.0.8 adds batching of several events into one cron run |
| Native GitHub tool | None. No built-in GitHub tool exists | Not available |

### Guard on unattended GitHub writes (new since v0.23.3)

`approval/detection/remote_vcs.py` at v1.0.8 sets the rule. A turn Hermes started by itself refuses these commands when its context's mode is `deny`, which is the default for `cron_mode`, `single_query_mode`, and `unattended_mode`. The covered turns are cron jobs, webhook and API sessions, Kanban, process, or delegation wake turns, and a `hermes chat -q` launched by a Hermes turn. The refused commands:

- `gh pr merge`
- `gh release create`, `gh release delete`, and `gh release edit`
- `gh api` writes: `-X`/`--method` POST, PUT, PATCH, or DELETE; `-f`/`-F`/`--input` fields on a REST endpoint; GraphQL mutations
- `git push` to `main` or `master`, and `git push --all` or `--mirror`

A push to any other branch still runs. `gh issue create`, `gh issue comment`, `gh issue edit`, and `gh issue close` match none of these rules, so an unattended job can still use them. The same work done through `gh api` is refused. To allow one rule for unattended jobs, add its rule key (for example `gh api write (POST/PUT/PATCH/DELETE or GraphQL mutation)`) to `command_allowlist`, or set the context's mode to `approve`. ([security docs](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/security.md), [source](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/approval/detection/remote_vcs.py))

This fits ADR 0009 well: issues are written through porcelain `gh issue` commands, and merging and human acceptance stay with a person.

### A caution for a public repository

The webhook docs warn that an agent-run route has the agent's built-in memory (`MEMORY.md`, `USER.md`) in its system prompt, "so a reply can repeat it". For a route that replies publicly, such as `github_comment`, they recommend a dedicated agent with no personal memory, or turning off `memory.memory_enabled` and `memory.user_profile_enabled` for that agent. The same reasoning applies to any Hermes turn that writes comments on this public repository's issues.

## MCP, and connecting Hermes to T3 Code

### Hermes as an MCP client

As documented at v1.0.8:

- Transports: stdio and Streamable HTTP (SSE with `transport: sse`). The default `protocol: auto` probes the 2026-07-28 stateless `server/discover` endpoint first and falls back to the legacy `initialize` handshake. In v0.23.3 the order was reversed: handshake first.
- Auth: static headers with `${ENV}` references, or `auth: oauth` (OAuth 2.1 with PKCE). Hermes identifies itself with a Client ID Metadata Document when the server supports one and otherwise falls back to DCR. Device-code login (`hermes mcp login <name> --flow device`) supports headless hosts when the authorization server offers it. Browser login pins its callback to loopback ports 27890–27894.
- Controls: per-server tool `include`/`exclude`, `trust: untrusted`, `tool_costs` and `spend_limit`, `lazy`, `supports_parallel_tool_calls`, and mTLS. One tightening since v0.23.3: on an `untrusted` server *every* tool call now needs approval, and a server's own `readOnlyHint` is ignored.
- Experimental **MCP events** (`events: true`): Hermes implements webhook delivery. The server POSTs events to the gateway's webhook listener, which needs a public HTTPS `platforms.webhook.extra.public_url`, and each event starts an agent run. Subscribing requires approval.
- New since v0.23.3: the `/mcp` picker and `hermes mcp enable|disable` for servers that plugins bundle (#163891), self-healing reconnects (#163815), wider OAuth compatibility (#162898), opt-in parallel calls (#158056), and `/reload mcp` replacing `/reload-mcp`.

### What T3 Code exposes (from T3 Code's own docs)

- **T3 Code as an MCP server for outside agents:** T3 Code publishes `https://<environment-address>/mcp` with OAuth ("no client ID or secret needed"). OAuth works only over `https://` or `localhost`. After sign-in, granted access ranges from read-only to full access. Tools include `t3_thread_launch`, `t3_thread_wait`, `t3_thread_read`, and `t3_thread_list`, and T3 Code supports MCP events with HTTPS webhook subscriptions. ([outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md))
- **T3 Code driving ACP agents:** T3 Code can run any ACP agent, including a "Local ACP command" entered as an executable plus literal arguments. ([providers-acp.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md))

### Three ways to connect them

1. **Hermes as orchestrator, as an MCP client of T3 Code.** Add T3 Code's `/mcp` URL as an HTTP MCP server with `auth: oauth`, and Hermes can launch and follow T3 Code threads. Nothing in either set of docs rules this out. Whether T3 Code's OAuth accepts Hermes's CIMD document or DCR, and whether it offers device-code login for a headless VM, is undocumented on both sides; only a test will tell. Without device flow, the browser login needs a loopback callback on the Hermes host. The docs describe copying the token files from another machine as a supported fallback.
2. **T3 Code as host, Hermes as an ACP agent.** Install Hermes's ACP extra and register `hermes acp` as a Local ACP command in T3 Code. Hermes keeps its own identity, memory, skills, and `mcp_servers`, and the ACP toolset excludes messaging delivery and cron management. This makes Hermes a coding agent inside T3 Code, the opposite of orchestration.
3. **Hermes as an MCP server.** The `mcp-serve` plugin (`hermes plugins install mcp-serve`, then `hermes mcp-serve`) exposes Hermes's messaging conversations and, optionally, its web, browser, vision, and skills tools to an MCP client. It moved out of core into this plugin before v0.23.3 ([#142556](https://github.com/NousResearch/hermes-agent/pull/142556), 2026-10-22), and `hermes mcp serve` now prints the new spelling.

For ADR 0010, the Hermes-only **baseline run** needs none of these: Hermes codes from the issue using its own tools and the `github` skill. Option 1 matches the trial's model, with Hermes as **orchestration platform** and T3 Code as **coding execution layer**, so it is the one to qualify for the comparison run.

## Gaps

- **No curated notes for v1.0.x:** v1.0.1–v1.0.8 defer to the unpublished v1.1.0 notes, and v0.23.4–v0.23.6 list some changes as "undocumented here on purpose". The v1.0.x findings rely on patch-note summaries plus a diff of the v0.23.3 and v1.0.8 docs; breaking changes that appear in neither would not show up here.
- **The docs often change wording without a behavior change.** For example, the cron docs now call the agent tool `cronjob_manage` where the v0.23.3 docs said `cronjob`, but the source already named the tool `cronjob_manage` at v0.23.3. Changes this report attributes to docs alone are hedged as such.
- **Hermes against T3 Code's OAuth is untested.** Neither project documents the pairing (CIMD or DCR acceptance, device flow).
- **GitHub MCP servers:** Hermes's docs still show `@modelcontextprotocol/server-github` as a stdio example. This research did not check that package's current status upstream.

## Sources

- Releases: [v0.23.3](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.3), [v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4), [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5), [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6), [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0), [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1) to [v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8), [v2026.9.24 (v0.21.5)](https://github.com/NousResearch/hermes-agent/releases/tag/v2026.9.24)
- Docs source at v1.0.8, compared with v0.23.3 (`website/docs/`): [cli-commands](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/reference/cli-commands.md), [mcp-config-reference](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/reference/mcp-config-reference.md), [features/mcp](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/mcp.md), [features/acp](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/acp.md), [features/cron](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/cron.md), [features/memory](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/memory.md), [profiles](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/profiles.md), [multi-profile-gateways](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/multi-profile-gateways.md), [security](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/security.md), [webhooks](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/messaging/webhooks.mdx), [github skill page](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/skills/bundled/software-development/software-development-github.md)
- Source at v1.0.8: [approval/detection/remote_vcs.py](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/approval/detection/remote_vcs.py), [tools/cronjob_tools.py](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/tools/cronjob_tools.py), [skills/software-development/github](https://github.com/NousResearch/hermes-agent/tree/v1.0.8/skills/software-development/github); at v0.23.3: [hermes_cli/version_info.py](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/hermes_cli/version_info.py)
- Pull requests cited inline, on `github.com/NousResearch/hermes-agent/pull/<number>`
- T3 Code: [README](https://github.com/pingdotgg/t3code/blob/main/README.md), [docs/user/outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md), [docs/user/providers-acp.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-acp.md), [docs/user/tools.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/tools.md)
