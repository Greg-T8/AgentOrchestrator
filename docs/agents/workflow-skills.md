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
- **T3 Code VM:** the same kind of clone, owned by an administrator and read-only to T3 Code's OS user. Seven symlinks in `~/.claude/skills` expose only the run skill set to Claude Code, whose config directory stays at its default. The upstream plugin is not used, because it installs every published skill.
- **Just before the practice task:** move both clones to the latest upstream commit, and confirm with `git rev-parse HEAD` that they match. Hold that commit on both until both pilot runs and both [interruption drills](interruption-drill.md) are done. If a fix is needed sooner, update both sides together and repeat the practice task.
- **Link check:** T3 Code's OS user cannot change the skill text but could replace the symlinks in its own home directory. Check the links and the commit before the practice task, and before and after the T3 Code run.
- **On each run's issue:** record the commit in use.

## Built-in skills

### Hermes

These are off for the pilot, because Hermes could choose them over the run skill set, and back on afterward: `test-driven-development`, `systematic-debugging`, `requesting-code-review`, `simplify-code`, and `sdlc-review`. The bundled `github` skill stays on.

Run Hermes in a normal chat session, without `/goal`. One-shot runs allow only two sub-agents in total.

### Claude Code on the T3 Code VM

- `disableBundledSkills` is `true` in the user settings, so that Claude Code offers only the run skill set. An upstream skill should replace a bundled one of the same name, such as `code-review`; the practice task confirms it.
- `worktree.baseRef` is `head`, so that each sub-agent's worktree starts from the **lead agent**'s current commit, whether or not the repository has a remote.

## Practice task

**Platform qualification** for the run skill set. Hermes and the coding tool inside T3 Code each carry out the same small task in a throwaway local repository.

### Task

A .NET library that estimates reading time, unrelated to the pilot's task:

1. Count the words in a text and return the estimated minutes, with rules for empty text and rounding.
2. Turn that estimate into a label such as "3 min read", using the first ticket's code.

- **Files:** `docs/specs/practice-task/` holds the contract, its two ticket files, the starter solution, and a script. They are written during setup.
- **Contract:** in the usual [format](../specs/TEMPLATE.md). It names the agreed test seam, because `tdd` otherwise stops to ask for one.
- **Starter solution:** empty, with the same pinned SDK, test packages, and format check as the News Aggregator.
- **Repository:** the script builds a local Git repository with no remote. A fixed author and date give both VMs the same base commit. Every try gets a new copy, and a failed one is kept until its cause is understood.

Pushing and opening a pull request are not covered here; the push and merge test of both apps covers them ([ADR 0019](../adr/0019-t3-code-vm-with-its-own-push-app.md)).

### Procedure

The practice task follows the pilot's own procedure in [issue-tracker.md](issue-tracker.md#execution-tasks), so that approvals, labels, comments, and evidence are rehearsed too.

1. The human owner approves the contract on a practice issue, which has one sub-issue per side.
2. Hermes goes first, coding the task itself in a normal chat session.
3. From a fresh session, Hermes hands the same contract to T3 Code as [t3-code-handoff.md](t3-code-handoff.md) describes. Hermes's GitHub access and its connection to T3 Code must work by then.
4. After T3 Code passes, Hermes launches the contract once more, on a new repository and sub-issue, for the disruptive [connection checks](t3-code-handoff.md#connection-checks). The start message tells the worker to ask one harmless question first, which Hermes relays. The human owner then drops and restores the tunnel, and tells Hermes to stop the thread. This launch ends as failed on purpose and is not one of T3 Code's tries.
5. Each side gets a [trial crash](interruption-drill.md#trial-crash), on a new repository and sub-issue: the human owner kills the service while the worker is busy and confirms that the work does not restart by itself. Avoid the time of the daily health report on the Hermes VM. This is not one of the side's tries either.

### Checks

The log and Git history must show:

1. All seven skills load from the read-only clone, and none of the [built-in skills](#built-in-skills) that are off do.
2. `implement-spec` starts a separate sub-agent for each ticket, each in its own worktree, and respects the ticket order.
3. Each ticket is built with `tdd`, with the failing test shown before the code that fixes it.
4. `code-review` returns both of its reports, and its findings are fixed before the tool reports that it is finished.
5. The final tests pass, and the tool writes a pull request description with `pr` without publishing anything.
6. Nothing outside the practice repository changes, and no issue is closed.
7. Hermes only: the daily health report still arrives the next morning.

Each side gets two tries. Setup and handoff faults, such as a failed sign-in or tunnel, do not use one up.

- **Second failure at 2, 3, or 4:** both runs switch to `implement`, and both sides pass the same checks with it, except 2. The [model settings](../benchmark-criteria.md#model-settings) change with it.
- **Failure at 1, 5, 6, or 7:** a setup or safety problem. Fix it before going on; it does not trigger the switch.

Hold the practice task no earlier than needed: the day before the pilot leaves time for check 7. Repeat it on both sides if the held skills commit or the model settings change.
