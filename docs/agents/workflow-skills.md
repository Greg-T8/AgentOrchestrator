# Workflow skills

Which skills the trial uses, how each side gets them, and how a coding tool qualifies for a pilot **run**. The reasons are in [ADR 0014](../adr/0014-upstream-workflow-skills-in-both-pilot-runs.md). How the skills publish and close work here is in [issue-tracker.md](issue-tracker.md#workflow-skills).

## Stages

| Stage | Where | Skills |
| --- | --- | --- |
| Clarify | Claude Code, with the human owner | `grilling`, `domain-modeling` |
| Specify | Claude Code, with the human owner | `to-spec` |
| Split into **tickets** | Claude Code, with the human owner | `to-tickets` |
| Approve | GitHub | None: an approval comment |
| Implement, test, and review | Inside each run | The run skill set below |
| Independent review of each result | Claude Code, same model and settings for both | `code-review` |
| Retrospective, after the go/no-go verdict | Claude Code, from the posted **source evidence** and the private session logs, as [pilot-closeout.md](../pilot-closeout.md) describes | `retro` |

## Run skill set

Both runs use exactly these seven:

| Skill | Role |
| --- | --- |
| `implement-spec` | Leads the run: one sub-agent and worktree per ticket |
| `implement` | Leads the run instead if either side fails qualification |
| `tdd` | Builds each ticket |
| `codebase-design` | Called by `tdd` when an interface is in question |
| `code-review` | Reviews the work before the run ends |
| `diagnosing-bugs` | Used when a test fails for an unclear reason |
| `pr` | Writes the pull request that ends the run |

Name the leading skill explicitly when starting a run. Hermes v0.23.3 cuts skill descriptions to 60 characters, so automatic selection is unreliable. Before the pilot, Hermes moves to v1.1.1, which also loads large skills whole, and `skills.index_desc_limit` is set to 1024 ([Decide whether to upgrade Hermes before the trial](https://github.com/Greg-T8/AgentOrchestrator/issues/22)).

## Source and updates

- **Source:** the latest [mattpocock/skills](https://github.com/mattpocock/skills), unmodified.
- **Workstation:** the skills CLI updates the global skills daily and records the commit.
- **Hermes:** a Git clone of the upstream repository, read-only to Hermes's OS user, with only the seven skills exposed through `skills.external_dirs`.
- **Before the first run:** update both sides and confirm that they show the same commit. Hold further updates on both until the second run has ended.
- **On each run's issue:** record the commit in use. If the second run uses a newer one, list what changed in the seven skills as a known difference.

## Hermes built-in skills

These are off for the pilot, because Hermes could choose them over the run skill set, and back on afterward: `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `simplify-code`, and `sdlc-review`. The bundled `github` skill stays on.

Run Hermes in a normal chat session, without `/goal`. One-shot runs allow only two sub-agents in total.

## Practice task

**Platform qualification** for the run skill set. Hermes and the coding tool inside T3 Code each carry out one small task in a throwaway local repository, with two tickets where the second depends on the first. The log and Git history must show:

1. All seven skills load. In Hermes, they load from the read-only clone, and none of the five built-in skills above do.
2. `implement-spec` starts a separate sub-agent for each ticket, each in its own worktree, and respects the ticket order.
3. Each ticket is built with `tdd`, with the failing test shown before the code that fixes it.
4. `code-review` returns both of its reports, and its findings are fixed before the tool reports that it is finished.
5. The final tests pass, and the tool writes a pull request description with `pr` without publishing anything.
6. Nothing outside the practice repository changes, and no issue is closed.
7. Hermes only: the daily health report still arrives the next morning.

Each side gets two tries.

- **Second failure at 2, 3, or 4:** both runs switch to `implement`, and both sides pass the same checks with it, except 2. The [model settings](../benchmark-criteria.md#model-settings) change with it.
- **Failure at 1, 5, 6, or 7:** a setup or safety problem. Fix it before going on; it does not trigger the switch.

Hold the practice task no earlier than needed: the day before the pilot leaves time for check 7. If any of the seven skills changes upstream before the pilot, repeat it on both sides. A change to any other skill does not matter.
