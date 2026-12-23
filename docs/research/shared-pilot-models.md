# Models that Hermes and a T3 Code provider can both run

Research for issue #21. Researched on 2026-12-23 against primary sources only: vendor documentation and prices read live that day, and source code at pinned tags. Nothing was installed, signed in to, or run, so "supported" here means "the source or documentation says so", not "tested". This feeds issue #25, which makes the choice.

Versions read: Hermes Agent v0.23.3 and v1.0.8, T3 Code v0.1.17, Codex CLI 0.180.0, OpenCode v2.6.7, and the current Claude Code documentation (latest release that day: v2.1.357).

## Short answer

- **Shared models exist in both families.** Hermes and T3 Code with Codex can both run OpenAI's GPT-6 models. Hermes and T3 Code with Claude Code can both run Anthropic's Claude models. OpenCode can run either family.
- **Effort can match** at `low`, `medium`, `high`, `xhigh`, and `max` for most of them. The defaults differ between tools, so both sides need an explicit setting.
- **Token counts can be collected on both sides, split into input, cached input, and output**, but not from one screen. Hermes stores them per session, with sub-agents in separate sessions. T3 Code's MCP run records carry no token counts, so the T3 Code run has to be counted from the coding agent's own records.
- **Sign-in is the main difference.** OpenAI documents use of a ChatGPT plan in third-party tools and lists Hermes. For Claude, Hermes's subscription route presents itself as Claude Code, which conflicts with Anthropic's published terms, so the Hermes side needs an API key.
- **Worktrees are the other difference.** Claude Code can give each sub-agent its own worktree. Codex and OpenCode have no such setting on their sub-agent tools; they need Git commands, or T3 Code's own `delegate_task` tool.
- **Upgrading OpenCode does migrate its shared database**, on first run of 2.x and again as 2.x releases add migrations.

## Compatibility

### Models

"Yes" means the tool's catalog or documentation names the model. Efforts are the levels both sides can send.

| Model | Hermes v0.23.3 | Hermes v1.0.8 | Codex | Claude Code | OpenCode 2.6.7 | Shared effort |
|---|---|---|---|---|---|---|
| GPT-6.2 Sol | Yes | Yes | Yes | No | Yes | `low` to `max` |
| GPT-6.2 Astra | Yes | Yes | Yes | No | Yes | `low` to `max` |
| GPT-6.1 Sol | Yes | Yes | Yes | No | Yes | `low` to `max` |
| GPT-6 Luna | Yes | Yes | Yes | No | Yes | `low` to `max` |
| GPT-6.3 Astra | Not named; may appear in the ChatGPT account's live list | Yes, from the ChatGPT account's live list; not in the API-key picker list | Yes (0.177.0+) | No | Yes | `low` to `max` on v1.0.8; `low` to `xhigh` on v0.23.3 |
| Claude Opus 5.5 | Yes | Yes | No | Yes | Yes | `low` to `max` |
| Claude Fable 5.2 | Yes | Yes | No | Yes (2.1.321+) | Yes | `low` to `max` |
| Claude Sonnet 5.5 | Not named; may appear in the live list | Yes | No | Yes | Yes | `low` to `max` |
| Claude Opus 5.6, Sonnet 5.6 | Not named; may appear in the live list | Not named; may appear in the live list | No | Yes (2.1.354+) | Yes | `low` to `max`, untested in Hermes |

Sources: Hermes [static catalog v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/hermes_cli/models_catalog_static.py) and [v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/hermes_cli/models_catalog_static.py), Hermes effort rules [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/agent/reasoning_effort.py) and [v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/reasoning_effort.py), [Codex model list](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/models-manager/models.json), [Claude Code model configuration](https://code.claude.com/docs/en/model-config), [OpenCode hosted model list](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/console/models.mdx).

The OpenCode column comes from OpenCode's own hosted service list. Availability through a direct OpenAI or Anthropic sign-in depends on that account and was not checked.

### Tools

| | Hermes | T3 Code with Codex | T3 Code with Claude Code | T3 Code with OpenCode |
|---|---|---|---|---|
| **OpenAI sign-in** | ChatGPT plan or API key | ChatGPT plan or API key | Not applicable | ChatGPT plan or API key |
| **Anthropic sign-in** | API key. A subscription route exists but conflicts with Anthropic's terms | Not applicable | Claude subscription, Console account, or API key | API key, or the user's own signed-in Claude Code |
| **Effort setting** | `agent.reasoning_effort`, `/reasoning` | `reasoningEffort` thread option | `effort` thread option | Model variant, such as `#high` |
| **Default effort** | `medium` | Per model; mostly `low` | `medium` on current models | Not checked |
| **Input, cached input, output** | Yes, per session, plus cache writes | Yes, per Codex thread, plus cache writes | Yes, per model, plus cache writes | Yes, per session, plus cache writes |
| **Where the counts are** | `state.db`, `sessions` table | Codex's own thread records | Transcripts, `/usage`, or OpenTelemetry | OpenCode's session database, or `opencode stats --json` |
| **Sub-agent counts** | Separate linked sessions; add them up | Separate threads; add them up | Separate transcripts; telemetry labels them | Separate linked sessions; add them up |
| **Sub-agents in own worktrees** | Yes, `delegation.worktree_isolation` | Not built in | Yes, `isolation: worktree` | Not built in |

The sections below give the source for each row.

## Evidence: Hermes

### Sign-in

- **OpenAI.** The `openai-codex` provider signs in to a ChatGPT plan with a device code and needs no Codex CLI. The `openai-api` provider uses an API key. ([providers, v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/integrations/providers.md), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/website/docs/integrations/providers.md)) Hermes's documentation says how plan quota is charged is "not currently documented".
- Both versions identify themselves to OpenAI's Codex endpoint as `hermes-agent`; a code comment says OpenAI requires that of third-party tools. ([v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/agent/codex_headers.py), [v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/codex_headers.py)) The login itself uses [the same OAuth client ID](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/hermes_cli/auth_constants.py) as [the Codex CLI](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/login/src/auth/manager.rs).
- **Anthropic.** Hermes takes an API key or OAuth. Its documentation says OAuth works only on a Claude Max plan with purchased extra usage credits, and that Pro cannot use it. ([providers](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/integrations/providers.md))
- On the OAuth route Hermes sends a system prompt saying it is Claude Code, replaces its own name with "Claude Code", and renames tools that would trigger third-party billing. ([v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/anthropic_adapter.py), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/agent/anthropic_adapter.py)) See [Subscription terms](#subscription-terms).
- Hermes can borrow an existing Codex or Claude Code login on the same machine. The refresh tokens are single-use, so sharing one can sign the other tool out. `auth.adopt_external_logins: false` turns borrowing off. ([security](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/security.md))

### Effort

- Set it with `agent.reasoning_effort`, `/reasoning <level>`, or a per-model entry in `agent.reasoning_overrides`. Unset means `medium`. ([configuration, v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/configuration.mdx), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/website/docs/user-guide/configuration.md))
- Hermes lowers a level the model does not accept instead of failing. In v0.23.3 it does not recognize GPT-6.3 Astra and so sends `xhigh` when asked for `max`. The same applies to GPT-6.1 Terra in both versions. ([v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/agent/reasoning_effort.py), [v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/reasoning_effort.py)) A run at `max` on those pairs would not match the other side, with nothing in the setting to show it.
- Sub-agents inherit the parent's model unless `delegation.model` or `delegation.reasoning_effort` is set. ([delegation](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/delegation.md))

### Model availability

- With an Anthropic API key, Hermes adds models from Anthropic's live list to its built-in one ([source](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/hermes_cli/models.py)). On the ChatGPT route it reads the account's live catalog ([source](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/hermes_cli/codex_models.py)). A model missing from the built-in list can therefore still be selectable.
- Claude Opus 5.6 and Sonnet 5.6 launched on 2026-12-21, after Hermes v1.0.8. Anthropic warns that code written for the 5.5 models can break on them, for example if it turns thinking off or edits earlier messages. ([release notes](https://platform.claude.com/docs/en/release-notes/overview)) Neither Hermes version lists them, so they carry more risk than the 5.5 models.

### Token counts

- The `sessions` table in `state.db` has input, output, cache-read, cache-write, and reasoning tokens for each session. `session_model_usage` splits them by model and by background task. ([schema, v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/persistence/sqlite/_schema_ddl.py), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/persistence/sqlite/_schema_ddl.py), [session storage](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/developer-guide/session-storage.md))
- Hermes's input count excludes cached tokens ([source](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/usage_pricing.py)). T3 Code's and Codex's input counts include them. Subtract before pricing, or cached tokens are charged twice.
- Each sub-agent has its own session row, linked by `parent_session_id`. Only the sub-agents' cost is added to the parent, not their tokens. ([v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/agent/subagents/results.py), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/tools/delegate_tool_child_run.py)) A run's total is the parent session plus every descendant.
- Background tasks such as compression use the main chat model by default, and `session_model_usage` records them by task.

### Worktrees

`delegation.worktree_isolation: true` gives each sub-agent its own worktree and branch from the current commit. It is off by default. ([v1.0.8](https://github.com/NousResearch/hermes-agent/blob/v1.0.8/apps/docs/content/en/user-guide/features/delegation.md), [v0.23.3](https://github.com/NousResearch/hermes-agent/blob/v0.23.3/website/docs/user-guide/features/delegation.md))

## Evidence: T3 Code

### Sign-in and effort

- T3 Code runs each coding agent with that agent's own sign-in. All three can be set up on a Linux machine without a browser: Codex by device code, Claude Code by pasting a code, and OpenCode by signing in on the server itself. ([Codex](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/providers-codex.md), [Claude](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/providers-claude.md), [OpenCode](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/providers-opencode.md))
- Effort is a per-thread option: `reasoningEffort` for Codex, with levels read from the CLI ([source](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/provider/CodexProvider.ts)), and `effort` for Claude ([source](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/provider/ClaudeModelCatalog.ts)).
- T3 Code refreshes its model list from its `main` branch while running ([source](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/provider/ModelManifest.ts)). The [current list](https://github.com/pingdotgg/t3code/blob/main/apps/server/src/provider/model-manifest.json) has Opus 5.6 and Sonnet 5.6, which v0.1.17 did not ship with. The list can therefore change between runs, so select a full model ID, not an alias such as `opus`.

### Token counts

- The run records T3 Code returns over MCP have the model, status, and times, but **no token fields** ([contract](https://github.com/pingdotgg/t3code/blob/v0.1.17/packages/contracts/src/orchestratorMcp.ts)). Hermes cannot read the T3 Code run's tokens that way.
- Internally, each turn stores input, cached input, cache creation, output, and reasoning tokens for the main agent. Sub-agent usage is stored as input and output only, with no cached split. ([contract](https://github.com/pingdotgg/t3code/blob/v0.1.17/packages/contracts/src/providerRuntime.ts)) That is not enough to price a run that uses sub-agents.
- The Usage page totals by provider and model over fixed periods, not by run. It leaves out Codex and Claude calls that write titles, commit messages, and pull request text. ([usage](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/usage.md))
- The full split therefore has to come from the coding agent's own records, described below.

### Worktrees

T3 Code's `delegate_task` tool can start a child agent in "a new prepared checkout from the parent commit", with a chosen provider and model. It is available to agents running inside T3 Code, whichever provider they use. ([tools](https://github.com/pingdotgg/t3code/blob/v0.1.17/apps/server/src/mcp/toolkits/orchestrator/tools.ts), [sub-agents](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/subagents.md)) The `implement-spec` skill would have to be told to use it.

## Evidence: coding agents

### Codex

- Current models accept `low` to `max`. Some also offer `ultra`, which Hermes lowers to the strongest level it can send, so it does not give a matched pair. GPT-6.3 Astra's `persistent` level appears in Hermes v1.0.8 on some routes; matching it was not examined. ([model list](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/models-manager/models.json))
- Token counts cover input, cached input, cache-write input, output, and reasoning ([source](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/protocol/src/protocol.rs)). They are kept per thread, and a sub-agent is a separate thread that records its parent's ID.
- Sub-agents inherit the parent's model and effort. The [sub-agent documentation](https://learn.chatgpt.com/docs/agent-configuration/subagents) warns about conflicts when several edit at once, and the [spawn tool](https://github.com/openai/codex/blob/rust-v0.180.0/codex-rs/core/src/tools/handlers/multi_agents_spec.rs) has no worktree or directory setting.
- With ChatGPT sign-in, model choice depends on the plan. OpenAI's [models page](https://learn.chatgpt.com/docs/models) lists fewer GPT-6.3 Astra levels on Plus than on Pro; whether that limits the CLI was not verified. The [authentication page](https://learn.chatgpt.com/docs/auth) recommends API keys for automation.

### Claude Code

- Effort runs from `low` to `max`. The `CLAUDE_CODE_EFFORT_LEVEL` environment variable overrides every other setting. Opus 5.6 and Sonnet 5.6 need v2.1.354 or later. Fable may be charged to usage credits instead of plan limits. ([model configuration](https://code.claude.com/docs/en/model-config))
- `isolation: worktree` gives a sub-agent its own worktree. It branches from the **default branch**, not the parent's current commit, by default. ([sub-agents](https://code.claude.com/docs/en/sub-agents)) `implement-spec` already tells each implementer to check its base and reset onto the integration branch.
- `/usage` shows input, output, cache read, and cache write per model for a session ([costs](https://code.claude.com/docs/en/costs)). OpenTelemetry reports the same four counts, with labels for effort and for main, sub-agent, or background requests ([monitoring](https://code.claude.com/docs/en/monitoring-usage)). That makes it the most direct source for a whole run.
- Sub-agent transcripts are separate files, deleted after 30 days by default ([sub-agents](https://code.claude.com/docs/en/sub-agents)).

### OpenCode

- OpenAI models work with a ChatGPT plan or an API key. Claude models work with an API key, or through a provider that runs the user's own signed-in Claude Code. ([providers](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/providers.mdx), [Claude Agent](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/claude-agent.mdx))
- Effort is a variant on the model name ([models](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/models.mdx)).
- Each session stores input, output, reasoning, cache-read, and cache-write tokens, and its parent's ID ([source](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/session/sql.ts)).
- The sub-agent tool has no worktree setting ([source](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/tool/plugin/subagent.ts)). A separate worktree tool exists ([tools](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/tools.mdx)).

### OpenCode database migration

**Yes, upgrading migrates the shared database.**

- T3 Code's documentation says not to run 1.x and 2.x side by side on one machine, because "OpenCode 2 converts the shared database on first run". Existing 1.x threads continue on 2.x. ([OpenCode provider](https://github.com/pingdotgg/t3code/blob/v0.1.17/docs/user/providers-opencode.md))
- The [1.x import](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/database/v1-migration.bun.ts) runs in the background at startup. It copies old sessions into new tables and deletes the old event log.
- Later 2.x releases also apply any [pending migrations](https://github.com/anomalyco/opencode/blob/v2.6.7/packages/core/src/database/migration.ts) at startup.
- `OPENCODE_DB` points OpenCode at a different database file ([troubleshooting](https://github.com/anomalyco/opencode/blob/v2.6.7/services/site/src/docs/content/troubleshooting.mdx)).
- No automatic backup or downgrade path turned up, but the search was not exhaustive. A new machine has nothing to convert. On an existing one, back up the file before upgrading.

## Subscription terms

### OpenAI

- OpenAI supports using a ChatGPT plan in other apps. Its help page lists Hermes Agent among "Apps with ChatGPT plan usage", and OpenCode and T3 among open-source integrations. Usage counts against the plan's existing limits. ([help article](https://help.openai.com/en/articles/20001542-using-your-chatgpt-plan-in-other-apps-and-sites), [documentation](https://learn.chatgpt.com/docs/sign-in-with-chatgpt))
- The developer documentation covers open-source and locally hosted apps, and gives a self-hosted VM as an example ([plan usage for open-source apps](https://developers.openai.com/siwc/token-sharing-open-source)). That flow issues each app its own client ID. Hermes's `openai-codex` login uses the Codex CLI's client ID instead, so it is not clear that the listing covers this login.
- If both runs use one plan, they share its limits. [Plans](https://learn.chatgpt.com/docs/pricing): Plus is $20 a month and Pro starts at $100.

### Anthropic

- Anthropic prohibits third-party tools that "misrepresent their identity to Anthropic's servers" or "attempt to route third-party traffic against subscription limits", and says such use may be enforced against ([login article](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)). Hermes's OAuth route does the first. **Use an API key on the Hermes side.**
- The [legal page](https://code.claude.com/docs/en/legal-and-compliance) says plan sign-in is for ordinary use of Claude Code and Anthropic's own apps. It does not prevent a user from signing in to the unmodified Claude Code program, which is what T3 Code drives.
- T3 Code drives Claude Code through the Agent SDK. Anthropic says Agent SDK and third-party app usage "still draw from your subscription limits", after pausing a planned change ([Agent SDK article](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan)). No page found names T3 Code, and the paused change could return.
- Max ($100 a month) includes $100 of monthly API credit, and Ultra ($200) includes $200. The credit covers the Claude API through a linked Console organization. ([credits](https://support.claude.com/en/articles/17154008-monthly-api-credits-for-max-ultra-and-team-plans), [plans](https://claude.com/pricing)) It might pay for Hermes's API key; the article does not mention third-party tools used that way.

## API list prices

US dollars per million tokens, read on 2026-12-23. The benchmark uses the price on the day of the first run, so check again then.

| Model | Input | Cached input | Cache write (short, long) | Output |
|---|---|---|---|---|
| GPT-6.3 Astra, GPT-6.2 Astra | 8.00 | 0.40 | 10.00, 20.00 | 40.00 |
| GPT-6.2 Sol, GPT-6.1 Sol | 2.00 | 0.10 | 2.50, 5.00 | 10.00 |
| GPT-6 Luna | 0.10 | 0.01 | 0.125, 0.25 | 0.50 |
| Claude Fable 5.2 | 8.00 | 0.20 | 10.00, 16.00 | 40.00 |
| Claude Opus 5.6, Opus 5.5 | 4.00 | 0.20 | 5.00, 8.00 | 20.00 |
| Claude Sonnet 5.6, Sonnet 5.5 | 2.00 | 0.10 | 2.50, 4.00 | 10.00 |

Sources: [OpenAI pricing](https://developers.openai.com/api/docs/pricing), [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing). Short and long cache writes are 30 minutes and 12 hours for OpenAI, and 5 minutes and 1 hour for Anthropic. OpenAI charges a whole request at 2 times input and 1.5 times output when its input passes 272,000 tokens. These Claude models have no such surcharge.

## Viable combinations

| | Hermes with Codex | Hermes with Claude Code | Hermes with OpenCode |
|---|---|---|---|
| **Models** | GPT-6.2 Sol, GPT-6.2 Astra, GPT-6.1 Sol, or GPT-6 Luna on either Hermes version; GPT-6.3 Astra best on v1.0.8 | Opus 5.5 or Fable 5.2 on either Hermes version; Sonnet 5.5 best on v1.0.8; the 5.6 models after a test | Either family |
| **For** | A plan can cover both sides, and OpenAI documents third-party use | Built-in worktree per sub-agent; telemetry that labels sub-agent tokens | One tool for both families |
| **Against** | No built-in worktree per sub-agent, so `implement-spec` needs Git commands or `delegate_task` | Hermes needs a paid API key; plan sign-in is safe only on the Claude Code side | No built-in worktree per sub-agent; database migrations on upgrade |

## Open questions

### Decisions this exposes

1. **How are cache writes priced?** [benchmark-criteria.md](../benchmark-criteria.md) prices input, cached input, and output. Both vendors charge more for cache writes than for plain input, and all four tools count them. Hermes's table and Claude Code's telemetry do not separate short from long cache writes, so the cache duration should be fixed or a rule chosen. OpenAI's long-request surcharge needs a rule too.
2. **Who collects the T3 Code run's tokens, and how?** Hermes cannot get them over MCP. Someone or something has to read the coding agent's records on the T3 Code machine.
3. **Is Hermes upgraded before the pilot?** This matters for GPT-6.3 Astra at `max` and for the newer Claude models.
4. **Which settings are pinned on both sides?** At least the full model ID, the effort, the sub-agent model and effort, and the model used for background tasks.

### Not verified

- Any combination actually running, including Hermes with Opus 5.6 or Sonnet 5.6.
- Which plans or API accounts the owner holds, and which models those accounts can use.
- Whether OpenAI's Hermes listing covers the `openai-codex` login.
- Whether Anthropic explicitly allows T3 Code with a Claude subscription.
- Where Codex writes sub-agent thread records on disk, and how completely a run's threads can be gathered after the fact.
- Whether `implement-spec` runs correctly through any of these agents. Issue #25 or the readiness gate would need a trial run.
