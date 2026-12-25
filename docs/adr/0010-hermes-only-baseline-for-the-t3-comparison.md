# Hermes-only baseline for the T3 Code comparison

Compare T3 Code against a baseline run in which Hermes codes the pilot task itself, on its own VM with its own tools, working from the same issue and approved specification revision in an isolated worktree. The issue, the specification, the orchestration platform, and the model and reasoning effort of each role are held constant. T3 Code drives a coding agent rather than being one, so the variable is T3 Code plus the agent it drives, and the comparison shows what the two add together. The measures and the go rule are in [benchmark-criteria.md](../benchmark-criteria.md).

## Considered Options

- **Manual handoff as the baseline**: kept only as the no-go fallback, because a human in the loop measures the human, not the tooling.
- **Hermes dispatching an existing coding CLI**: rejected as the baseline because it introduces a second execution layer and blurs what T3 Code contributes.
