# T3 Code: providers, intake routes, and run evidence

Research for issue #3. It answers what T3 Code does today, which coding providers it drives on Windows, how work can reach it from outside, how its MCP endpoint is secured, and what it records about a run that could serve as **source evidence** for a **worker result**.

Sources are primary only: the [pingdotgg/t3code](https://github.com/pingdotgg/t3code) repository (docs and source on `main` at commit `fb88a6e90112`, read on 2026-12-22) and its release notes. The latest stable release is **v0.1.17** (2026-12-19); nightly builds (`0.1.18-nightly.*`) ship several times a day. The user docs that matter here (`install.md`, `workflows.md`, `providers-opencode.md`) are identical at the v0.1.17 tag and on `main`; `outside-agents.md` differs only by the newer `t3 thread send --fresh` flag. Where this note cites source code, it describes `main`, which can be ahead of the stable release.

_Corrected 2026-12-23: this note first said that `t3 thread show --json` can read the timeline. In the v0.1.17 source (`apps/server/src/cli/thread.ts`) it returns only thread details, messages, and the last error. Tool calls need `t3_thread_read` over MCP._

## Summary

- T3 Code is a control plane, not a coding agent. A T3 Code server runs on the machine that holds the code and drives provider CLIs already installed there. Desktop, web, and phone apps are clients of that server.
- On Windows it runs as a desktop app (`winget`/`scoop`) or a `t3` CLI with a background service. Codex, Claude Code, and OpenCode are all supported providers. The docs list no Windows-specific limits for those three; the only Windows caveat in the provider docs is for Grok Build.
- There is **no built-in "work this GitHub issue" dispatch**. Work can arrive through five routes: the MCP endpoint (`t3_thread_launch`), the `t3 thread` host CLI, scheduled tasks with a webhook trigger, workflows (Labs) with an issue/PR trigger, and prompt links (which only prefill a draft).
- The MCP endpoint is Streamable HTTP at `/mcp` on the T3 Code server, secured with PKCE OAuth for outside clients. OAuth needs `https://` or `localhost`, so a client on another machine needs T3 Connect or Tailscale HTTPS; plain-HTTP LAN addresses cannot complete sign-in.
- Per run, T3 Code records the thread, its runs with status and timestamps, a timeline of messages and tool calls (including command output and exit codes), the worktree path and branch, per-turn diffs, and linked PRs and issues. These are readable live over MCP; `t3 thread show --json` gives only thread details and messages. There is no whole-thread export, so the evidence must be captured while the server still holds it.

## What T3 Code does

The user guide calls T3 Code "an open-source control plane for coding agents" that gives the agents already installed on a host "one fast, unified interface across desktop, web, and mobile" ([docs/user/README.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/README.md)). Key points from the same page:

- A **server** (the "environment") runs on the machine that holds the code and provider CLIs. Desktop, browser, and phone are clients.
- "T3 Code is not a harness on its own": it drives Claude Code, Codex, Grok Build, Google Antigravity, OpenCode, Kiro, Pi, Muse Code, fx, or any ACP agent, and can switch provider or model mid-thread.
- Each task is a **thread**. A thread runs in the project's checkout or in a **New worktree** with its own branch and working directory.
- **Permission modes** per thread: Supervised, Auto-accept edits, Auto, Full access.
- Code and prompts go from the host to the provider directly, "never through T3 Code servers". The host must stay awake for agents to run.

Usage telemetry is on by default (hashed IDs, provider and model names, token counts, timings) and can be turned off with `T3CODE_TELEMETRY_ENABLED=false` or `DO_NOT_TRACK=1` ([docs/user/faq.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md), [docs/user/telemetry.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/telemetry.md)).

v0.1.17's headline changes are voice notes, terminal browser links, GitHub account selection by owner or repository, a beta screen-sharing broadcast mode, pasted-API-key detection, moving No project threads between machines, and `/fork` from the composer ([release v0.1.17](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17)).

## Providers on Windows

Install routes on Windows ([docs/user/install.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md)):

- CLI: `irm https://t3.codes/install.ps1 | iex` (or `npx t3@latest` to try once). `T3CODE_CHANNEL=nightly` selects nightly; `T3CODE_VERSION` pins a version.
- Desktop: `winget install T3Tools.T3Code` or `scoop install extras/t3code`.
- Background service: on Windows it "runs windowless via Task Scheduler … while signed in and auto-restarts on exit. Lock the screen instead of signing out for unattended access" ([docs/user/background-service.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/background-service.md)).
- WSL: the desktop app can run agents and projects inside a chosen WSL distro, with provider CLIs installed in that distro.

Provider setup happens "on the environment's machine" in **Settings → Providers** ([install.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/install.md#providers)):

| Provider | How T3 Code uses it | Windows notes in the docs |
| --- | --- | --- |
| Codex | Runs the Codex CLI with the CLI's own sign-in (ChatGPT, device code, or API key); T3 Code can install it ([providers-codex.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-codex.md)) | None |
| Claude Code | "Drives your Claude Code installation, login, skills, and plugins"; installs with Anthropic's installer if missing ([providers-claude.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-claude.md)) | None |
| OpenCode | Requires OpenCode 1.14.19+ (limited support) or 2.0.18+; runs a managed local OpenCode server or connects to an external one ([providers-opencode.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-opencode.md)) | None. Do not run 1.x and 2.x on the same machine. |
| Grok Build | Cursor SDK | On Windows the SDK has no filesystem sandbox; Auto and Supervised run without filesystem isolation, and Auto-accept edits cannot start ([providers-grok.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/providers-grok.md)) |
| Others | Antigravity, Kiro, Pi, Muse Code, fx, ACP Registry agents (for example GitHub Copilot) | Antigravity's managed runtime supports Windows x64/ARM64; Kiro has a PowerShell installer |

The FAQ answers "Does it work on Windows, Mac, and Linux?" with "Yes, all three (desktop app and CLI)" ([faq.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/faq.md)).

Internally, each provider is an adapter under `apps/server/src/orchestration-v2/Adapters/` (for example `CodexAdapter.ts`, `ClaudeAdapter.ts`, `OpenCode2Adapter`).

## Routes for receiving work

### 1. Orchestrator MCP endpoint (outside agents)

The doc the ticket names, `docs/orchestration-v2/orchestrator-mcp-server.md`, **no longer exists on `main`**. It was removed on 2026-11-23 in "docs: prune internal and operations docs and enforce them in review (#41330)". The user-facing replacement is [docs/user/outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md), and the auth model is in [docs/internals/04_environment-auth.md](https://github.com/pingdotgg/t3code/blob/main/docs/internals/04_environment-auth.md).

What an outside agent can do: "Connect external agents (Claude Code or Codex in your terminal, ChatGPT, or any OAuth-capable MCP client) to your T3 Code environment over MCP to read projects/threads, launch and message threads, and monitor events" ([outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md)).

- Run and follow work with `t3_thread_launch`, then `t3_thread_wait` or `t3_thread_read`. `t3_thread_launch` takes a project, a title, the first `message`, an optional model, runtime and interaction modes, an optional `outputSchema` for a typed result, a `clientRequestId` for safe retries, and a `workspaceStrategy` of `worktree` (from a base ref), `existing_worktree`, or `root` (the project checkout, the default) (source: `apps/server/src/mcp/toolkits/project/tools.ts`).
- Tools that act as a running T3 thread (`delegate_task`, `create_threads`, `request_secret`, `html_render`, `preview_*`, `device_*`, `t3_worktree_handoff`) work only for agents running inside T3 Code.
- **MCP Events** (`io.modelcontextprotocol/events`): clients can poll, stream, or subscribe through HTTPS webhooks (leases up to one hour; the latest 1,000 milestones are buffered in memory) for turn, approval, guest, PR watch, and workflow events.

### 2. Host CLI: `t3 thread`

"On the server machine itself, drive threads directly without OAuth" ([outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md#host-scripts-t3-thread)):

```sh
id=$(t3 thread start . "Find why the tests are slow")
t3 thread send "$id" "Now fix it" --wait
t3 thread show "$id"
```

Options include `--worktree <base-branch>`, `--provider`/`--model`, `--option` (for example reasoning effort), and `-` to read the prompt from stdin. `--wait` prints the reply and exits `1` on failure or stop and `2` when the thread needs user input; `--json` gives structured output including the thread ID. This is the only route that needs no network exposure, but it must run on the T3 Code host.

### 3. Scheduled tasks with a webhook trigger

A scheduled task can use **On webhook** as its schedule "to trigger runs from external services (e.g., GitHub PR or CI events)". A public URL requires a T3 Connect tunnel. Prompts can include placeholders such as `{{body.path}}`, and placeholder values are wrapped in `<webhook-data-…>` tags with `$`, `@`, and leading `/` neutralized. Requests can require a GitHub-style HMAC signature (`x-hub-signature-256`), be filtered on headers or body fields, and be deduplicated by delivery ID ([docs/user/project-settings.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/project-settings.md#scheduled-tasks-and-webhooks)).

### 4. Workflows (Labs) with an issue trigger

Workflows are durable TypeScript scripts that chain agent steps, code steps, schedules, webhooks, issue and PR triggers, and human approvals (`ask`). They are off by default (**Settings → Labs → Workflows** or `"workflowsEnabled": true`). The **Issues & PRs** trigger "triggers automatically on new issues or PRs via Settings → Source control & issues (polled ~every minute; only items opened after the workflow first loads)". A run can name an issue as its `subject`, and each agent step runs in a regular, hidden thread that can be opened from the run ([docs/user/workflows.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/workflows.md)).

This is the nearest thing to direct GitHub issue intake. It polls outward, so it needs no inbound exposure. It fires on newly opened items only, so it does not express "start when the issue is approved or labeled".

### 5. Prompt links

`https://app.t3.codes/new?prompt=…&repo=owner/name` opens a prefilled draft. Links "never auto-send or change your permission mode, branch, or worktree" ([docs/user/prompt-links.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/prompt-links.md)). This is a manual handoff aid, not dispatch.

### What GitHub issue support exists inside threads

T3 Code has an **Issues** view for GitHub, GitLab, Azure DevOps, Forgejo, Linear, and Jira Cloud, where you can browse, comment on, edit, and transition issues. Issues can be linked to a thread, and agents can call `link_issue`. Remote issue writes require the `source-control:write` scope ([docs/user/source-control.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/source-control.md#issues)). The MCP issue toolkit gives agents `list_issues`, `read_issue`, `create_issue`, `comment_on_issue`, `set_issue_state`, `link_issue`, `unlink_issue`, and `list_thread_issues` (source: `apps/server/src/mcp/toolkits/issues/tools.ts`). A thread's agent can therefore read the issue that the task came from, comment on it, and link it, but nothing creates a thread from an issue except the workflow trigger above.

## MCP transport and authentication

- **Transport.** Streamable HTTP at `https://<environment-address>/mcp`; for example `claude mcp add --transport http t3 https://<environment-address>/mcp`. `t3 mcp url` prints the endpoint on a headless host ([outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md)).
- **Outside clients use OAuth.** "Outside agents authenticate on `/mcp` via PKCE OAuth … with stateless client registration so unauthenticated callers cannot grow server state." Users grant either read-only access or a runtime-mode ceiling rather than raw scopes. Every other HTTP and WebSocket route rejects these `mcp-client` sessions, and every MCP tool declares its access level statically in `McpToolAccess.ts` ([04_environment-auth.md](https://github.com/pingdotgg/t3code/blob/main/docs/internals/04_environment-auth.md)).
- **Approval.** The first connection is approved through a T3 Connect account, an already-authorized browser, or a one-time pairing code (`t3 auth pairing create`). Grants are **Read only** or **Supervised → Full access**. Managing workflow runs or approval-skipping modes requires Full access. Sign-ins last 30 days and can be revoked in **Settings → Sharing & access** ([outside-agents.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/outside-agents.md#approve-access-and-permissions)).
- **Agents inside T3 Code** get the same endpoint with a bearer credential scoped to the environment, parent thread, provider instance, and provider session. It expires on a maximum lifetime or when idle, is revoked when the session ends, and is not persisted. This is from the removed MCP server doc (last version before commit `780db269df`), so treat it as historical design; the current auth doc still says local MCP commands "belong to one provider session".

### Can it be kept private?

Yes, with a trade-off in reach:

- The MCP endpoint shares the T3 Code server's listener. On an untrusted network, set `T3CODE_HOST=127.0.0.1` in `service.env` to keep the server on loopback; direct LAN connections otherwise use plain HTTP ([background-service.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/background-service.md#local-network-access)). A managed policy that omits `remote` "restricts the server to loopback" and disables LAN, Tailscale Serve, and T3 Connect ([managed-policy.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/managed-policy.md)).
- **OAuth requires `https://` or `localhost`.** "Plain `http://` LAN/Tailscale addresses cannot complete OAuth." So an MCP client on another machine, such as Hermes on its Linux VM, needs one of:
  - **Tailscale HTTPS** (`t3 serve --tailscale-serve`): private to the tailnet, no third-party relay ([remote-access.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md#tailscale-https)).
  - **T3 Connect**: a hosted tunnel tied to a T3 Connect account, required for cloud assistants and for public webhook URLs. It is private in the sense of authenticated, but it routes through the vendor's relay.
- Without either, the only private route is `t3 thread` (or a localhost MCP client) on the workstation itself.
- Pairing scopes can be narrowed (`--scope orchestration:read`, `source-control:write`, and others) ([remote-access.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/remote-access.md#manage-or-revoke-access)).

## What T3 Code records about a run

| Evidence | What is recorded | How to read it |
| --- | --- | --- |
| Thread | ID, title, project, provider instance, model, runtime and interaction modes, `createdBy` and `creationSource`, status, branch, `worktreePath`, parent and fork/subagent relation, linked PRs, run and item counts | `t3_thread_read` (`thread`), `t3 thread show --json` |
| Runs | Per run: ID, ordinal, status, provider, requested and executed model, `requestedAt`, `startedAt`, `completedAt`. Status is one of `preparing`, `queued`, `starting`, `running`, `waiting`, `completed`, `interrupted`, `failed`, `cancelled`, `rolled_back` | `t3_thread_read` (`recentRuns`), `t3_thread_wait` |
| Timeline | Messages and every tool-call item with type, status, title, command description, file operation, and actor | `t3_thread_read` (activity view) |
| Commands and test output | Activity log shows "commands, tool inputs, status, and exit codes"; each call's output can be expanded, and long logs show the most recent output ([activity-log.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/activity-log.md)) | Activity view in the app; `t3_thread_read` activity items |
| Typed result | A turn sent with `outputSchema` returns JSON `output` | `t3_thread_wait` |
| Diffs | Per-turn changes (excluding files brought in by pull, merge, or rebase), uncommitted changes, the branch against its base, and up to 100 local commits ([diffs.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/diffs.md)) | Diff pane (web and desktop) |
| Worktree | Isolated branch and working directory per thread; checkpoints let you rewind files ([composer.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/composer.md)) | `t3_worktree_status`, `t3_worktree_list` |
| PRs and issues | Linked PRs (auto-linked by branch), PR watch with CI, linked issues | Thread detail, `list_thread_issues` |
| Workflow runs | Steps, checkpoints, questions with `answeredAt` and `answeredBy`, subject issue or PR | `t3 workflow show <run>` |

The thread and run fields come from `OrchestratorMcpThreadDetail`, `OrchestratorMcpThreadRun`, and `OrchestratorMcpThreadWaitResult` in `packages/contracts/src/orchestratorMcp.ts`, and the run status values from `OrchestrationV2RunStatus` in `packages/contracts/src/orchestrationV2.ts`.

Limits for evidence:

- "T3 Code does not have a whole-thread export command"; the store lives in the `userdata` directory under the T3 home ([thread-migration.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-migration.md)). Evidence for a public issue has to be pulled out through `t3_thread_read`, `t3 thread show --json`, or Git (the branch and PR) and then reviewed against the publishing rule.
- Threads settle automatically after 7 days of inactivity or when their PR merges or closes; settled threads stay searchable ([thread-sidebar.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/thread-sidebar.md#settle-snooze-and-archive)). Worktree cleanup rules can delete worktrees ([project-settings.md](https://github.com/pingdotgg/t3code/blob/main/docs/user/project-settings.md)).
- Test output is recorded only as the output of the command the agent ran. There is no separate test-result artifact.
- Recorded `worktreePath` values and command output can contain home-directory paths and hostnames. Scrub them before attaching anything to a public issue.

## What this means for the trial

- **Task owner stays GitHub.** T3 Code's issue features can link and comment on the trial's issues, but they do not replace the approval gate in [ADR 0009](../docs/adr/0009-github-issues-as-task-owner.md). The workflow issue trigger fires on new issues, not on approval, so it would need a workflow `ask` step or a label check to respect the gate.
- **Simplest dispatch for the comparison** is a manual or scripted `t3 thread start --worktree <base> --json` on the workstation, or `t3_thread_launch` with `workspaceStrategy: worktree` from an MCP client. Either gives a thread ID and run status that can be referenced from the issue.
- **Hermes driving T3 Code over MCP** from its VM requires Tailscale HTTPS or T3 Connect, because OAuth will not complete over plain-HTTP LAN. That is the "private authenticated integration check" in [ADR 0005](../docs/adr/0005-keep-coding-execution-integration-optional.md); Tailscale HTTPS is the route that avoids a third-party relay.
- **Execution visibility** is where T3 Code adds the most over a Hermes-only baseline: per-run status and timestamps, a tool-call timeline with exit codes, per-turn diffs, worktree isolation, and event subscriptions.

## Gaps where primary sources were silent

- **The named MCP doc is gone.** `docs/orchestration-v2/orchestrator-mcp-server.md` was removed on 2026-11-23. Details such as credential lifetimes for in-thread agents now live only in source code and the removed doc's history.
- **Default bind address.** The docs say how to force loopback (`T3CODE_HOST`) and enable LAN (`--lan`), but not what `t3 serve` or the desktop app binds to when neither is set.
- **Windows specifics for Codex, Claude Code, and OpenCode.** No doc states Windows-specific behavior or limits for these three, such as sandboxing in restricted permission modes on native Windows versus WSL. This needs to be checked hands-on.
- **Which issue tools outside MCP clients can call.** The issue tools are declared as read and write tools, but the docs do not say whether an outside client (as opposed to an agent inside a thread) sees them.
- **Evidence retention.** No doc states how long run records, activity items, or checkpoints are kept beyond the settle and cleanup rules, or the format of the `userdata` store.
- **Workflow issue trigger filtering.** The docs do not say whether the issue trigger can filter by label or repository beyond the project binding.
