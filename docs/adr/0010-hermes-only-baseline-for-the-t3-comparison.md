# Hermes-only baseline for the T3 Code comparison

Compare T3 Code against a baseline run in which Hermes codes the pilot task itself, on its own VM with its own tools and model, working from the same issue and approved specification revision in an isolated worktree. With the issue, the specification, and the orchestration platform held constant, the coding execution layer is the only variable, so the comparison shows what T3 Code adds.

## Considered Options

- **Manual handoff as the baseline**: kept only as the no-go fallback, because a human in the loop measures the human, not the tooling.
- **Hermes dispatching an existing coding CLI**: rejected as the baseline because it introduces a second execution layer and blurs what T3 Code contributes.
