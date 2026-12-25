# Claude Code in T3 Code, with models split by role

T3 Code drives Claude Code. In both pilot **runs**, the **lead agent** uses Claude Opus 5.6 at `low` effort and every sub-agent uses Claude Sonnet 5.6 at `medium`, because planning needs the stronger model while well-specified building does not, and sub-agents use most of a run's tokens. What is held constant between the runs is therefore the model and effort of each role, not one model. Both sides sign in with API keys paid for by the API credit included in the human owner's Claude plan. The settings, fallbacks, and spending limits are in [benchmark-criteria.md](../benchmark-criteria.md#model-settings).

## Considered Options

- **Codex on a ChatGPT plan**: rejected because it has no built-in worktree per sub-agent, which `implement-spec` needs, and because a plan sign-in would store a login of the human owner's on the T3 Code VM, against [ADR 0019](0019-t3-code-vm-with-its-own-push-app.md). It looked cheaper until the included API credit was found.
- **OpenCode**: rejected because it has no built-in worktree per sub-agent either, and its upgrades migrate its database.
- **Hermes on the Claude plan itself**: rejected because Hermes's subscription route presents itself as Claude Code, which conflicts with Anthropic's terms.
- **One model for everything**: rejected in favor of the stronger model where planning happens and the cheaper one where most tokens go.
- **Opus for the code reviews inside a run**: rejected because they run as sub-agents. Routing only those elsewhere would leave the choice to the lead agent on each call, and a wrong pick could leave the runs on different models unnoticed.
- **The 5.5 models**: the first choice while Hermes v1.0.8 was the target, because it did not list the 5.6 models. Hermes v1.1.1 does, at the same price. They remain the fallback.

## Consequences

- The 5.6 models were released on 2026-12-21, and no part of this combination has been run. The **practice task** has to prove it on both sides.
- The credit does not roll over, and requests stop when it runs out, so it limits when the pilot can start.
- If the runs switch from `implement-spec` to `implement`, the lead agent writes the code, so the split no longer applies and Sonnet 5.6 at `medium` does everything.
