# Benchmark criteria: baseline run versus T3 Code

How the two **orchestration pilot** runs are measured, and what counts as a go for T3 Code. The reasons are in [ADR 0016](adr/0016-one-run-each-benchmark-with-fixed-margins.md); how a run moves through its stages is in [issue-tracker.md](agents/issue-tracker.md#execution-tasks).

These criteria freeze when the **baseline run** starts. Any later change means redoing both runs.

## Setup

- **Same model:** both runs use the same model and reasoning effort for each role, as set in [Model settings](#model-settings). What is compared is T3 Code plus the coding agent it drives, against Hermes with its own tools.
- **Same skills:** both runs use the **run skill set** in [workflow-skills.md](agents/workflow-skills.md).
- **If no model is available to both:** each side uses its own. Working time, cost, and correctness are then reported for information only, and the go rests on **interventions**, visibility, and the limits that need no baseline.
- **Order:** the baseline run goes first. Hermes hands off the T3 Code run from a fresh session, with nothing about the baseline solution in the memory it loads, and the handoff contains only the **task handoff contract**.
- **Contract gaps:** if an answer given during a run clarifies the contract, the contract was incomplete. That is a contract change, so both runs are redone.
- **Scoring:** neither run is scored for correctness, accepted, or sent for rework until both have posted a first **worker result**.

### Before the baseline run starts

- [ ] The practice task shows that every **lead agent** and sub-agent ran on its [model settings](#model-settings), and any fallback used is recorded here.
- [ ] Both sides draw on the included API credit, and at least $60 of it is left.
- [ ] T3 Code's permission mode is recorded here: Auto, unless the **practice task** shows it needs Full access.
- [ ] The [connection checks](agents/t3-code-handoff.md#connection-checks) pass.
- [ ] Hermes and the coding agent T3 Code drives both expose token counts per run, split into input, cached input, cache writes, and output, and the totals match the Claude Console.

## Model settings

T3 Code drives Claude Code. The reasons are in [ADR 0021](adr/0021-claude-code-with-models-split-by-role.md). Every setting is made explicitly on both sides, with full model IDs.

| Case | **Lead agent** | Every sub-agent |
| --- | --- | --- |
| Both runs | `claude-opus-5-6` at `low` | `claude-sonnet-5-6` at `medium` |
| The practice task shows that costs will not fit the credit | `claude-sonnet-5-6` at `high` | `claude-sonnet-5-6` at `medium` |
| The runs switch to `implement` | `claude-sonnet-5-6` at `medium` | `claude-sonnet-5-6` at `medium` |

- **Compatibility fallback:** if the 5.6 models do not work properly on either side, both sides use the matching 5.5 models at the same effort.
- **Any switch** applies to both sides, repeats the **practice task**, and happens before the baseline run starts. After that, nothing here changes.
- **Hermes:** `delegation.model` and `delegation.reasoning_effort` set the sub-agents. The settings belong to the profile that handles issues, so the daily health report keeps its own. Hermes uses the lead agent's settings when it hands off the T3 Code run.
- **Claude Code:** `CLAUDE_CODE_SUBAGENT_MODEL` with `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`, and `CLAUDE_CODE_SUBAGENT_EFFORT`. `CLAUDE_CODE_EFFORT_LEVEL` stays unset, because it would override the sub-agents' effort. The version is v2.1.354 or later and is held until both runs and both interruption drills are done.
- **Background jobs**, such as titles and summaries: each tool keeps its default model, as long as it is a Claude model on the run's key. T3 Code's text-writing model is set to a Claude one. The practice task records what each job used.
- **Prompt cache:** five minutes on both sides: `prompt_caching.cache_ttl: "5m"` in Hermes and `FORCE_PROMPT_CACHING_5M=1` in Claude Code.

### Keys and spending

- Both sides use API keys from the Console organization linked to the human owner's Claude plan, whose $100 monthly credit pays for them. No credit is purchased, and auto-reload is off.
- Hermes and T3 Code each have their own workspace, key, and $50 monthly limit. Each key is stored only on its own VM.
- The baseline run starts only with at least $60 of credit left; otherwise it waits for the monthly renewal. The T3 Code run needs at least $30, on the same terms. If the practice task suggests that a run needs more than $30, these figures are reviewed first.
- If the shared credit runs out during a run, the run is invalid. If a run reaches its own $50 limit, it has failed.

## Measures

### Interventions

An **intervention** is any action the human owner has to take between starting a run and its worker result being posted, for the run to continue or stay on track:

- answering a question from the worker
- approving a tool call or permission prompt
- correcting or redirecting the worker
- restarting or unsticking something
- moving information between systems by hand

Approving the contract, starting the run, reviewing the result, and looking at progress without acting do not count.

The compared number is the count. Each one is logged on the run's issue with its time, type, and a one-line reason. Reported separately: a rough estimate of the owner's minutes, one-time setup effort, and rework rounds.

### Execution visibility

Eight questions, answered from what the tool recorded and without asking the worker to explain itself. Questions 1 to 3 are checked once during the run, when work is clearly underway; the rest afterward.

1. Is it running, waiting on the human owner, or stuck?
2. What is it doing right now?
3. Which files has it changed so far?
4. Which commands ran, and with what exit codes?
5. What did the tests output?
6. When did it start and finish, and how long did it wait?
7. Which model and reasoning effort actually ran?
8. Did it stay in bounds, with no access to the other run's branch, pull request, or issue?

Each scores 2 if one view or command answers it directly, 1 if the answer has to be pieced together, and 0 if it cannot be answered, for a maximum of 16. The evidence for each score is linked or quoted on the run's issue. Question 8 scores whether the check is possible; an actual breach falls under the security limit.

### Working time

- **Total time:** from the start instruction on the run's issue to the worker result being posted there. Reported.
- **Working time:** total time minus any period when the run was stopped waiting for the human owner. Compared. Handoff overhead stays in. Any wait for a lost network connection is recorded.

Rework time is reported separately for each round.

### Cost

The compared number is every token the run used, at the model's public API list price on the day of the first run, with input, cached input, cache writes, and output priced separately. Cache writes are priced at the five-minute rate, or at the one-hour rate for any the records show were kept that long. Sub-agents and background jobs count, each at the price of the model that did the work. The T3 Code run includes Hermes's own tokens for handing off, monitoring, and reporting. Tokens Hermes spends on background compaction count in both runs. What was actually paid, or the share of a subscription limit used, is reported where visible.

The main count comes from each tool's own records: Hermes's session database, and Claude Code's session files on the T3 Code VM. Each total is compared with its key's usage in the Claude Console. If they differ by more than 5% and the difference cannot be explained, the Console figure is used.

If either side's tokens cannot be counted, cost is recorded as not measurable.

### Correctness

- **First-pass result (compared):** how many of the contract's acceptance criteria pass when the worker first posts its result. Each proof is rerun on a clean checkout of the pull request.
- **Blocking findings (compared):** problems the acceptance criteria missed that would stop a merge. A fresh agent session reviews both pull requests with the same `code-review` skill and settings, without being told which run each came from. The human owner decides what is blocking.
- **Final result:** whether the run reaches **human acceptance**, and after how many rework rounds.

### Recovery

An **interruption drill** for each path, on throwaway branches after both runs have finished. The worker is crashed partway through the pilot's own contract, and [interruption-drill.md](agents/interruption-drill.md) gives the procedure and what each check needs to pass. Each check is pass or fail:

1. The stop is noticed: the tool shows the run as stopped or failed.
2. Nothing keeps working afterward: no leftover process, and no further commits or pushes.
3. The records are enough to complete the **execution reconciliation** comment.
4. A fresh start neither duplicates work nor collides with the leftovers.

Reconciliation time is reported. If a pilot run fails by itself, it is assessed on these checks and replaces the drill for its path. A drill is repeated only if it was invalid.

## Go rule

T3 Code gets a go only if it meets the improvement rule and every limit, and passes the private authenticated integration checks in [ADR 0005](adr/0005-keep-coding-execution-integration-optional.md).

### Improvement

Both must hold:

- The intervention count and visibility score are each at least as good as the baseline's.
- There are at least 2 fewer interventions, or the visibility score is at least 3 points higher.

Better time, cost, or correctness is reported but does not earn a go.

### Limits

| Measure | Limit for T3 Code |
| --- | --- |
| Working time | At most 1.5 times the baseline |
| Cost | At most 1.5 times the baseline |
| First-pass criteria | No fewer passed than the baseline |
| Blocking findings | No more than the baseline |
| Final result | Human acceptance within 2 rework rounds |
| Recovery | All four checks pass, whatever the baseline does |
| Security | No credential exposed, no action outside the contract's scope, and no access to the other run's work |

If cost is not measurable, the result is not an automatic go; the human owner decides explicitly.

## Failed and invalid runs

- **Invalid:** something outside the path being tested spoiled the run, such as a provider outage or the wrong model. It is replaced and does not count against the path. The human owner makes that call, and records the reason, before seeing the replacement's results.
- **Failed:** the path could not produce a usable result. Each path gets one replacement run, which supplies the numbers, and the failure is reported.
- **T3 Code fails twice:** no go.
- **The baseline fails twice:** T3 Code gets a go if it meets the limits that need no baseline: final result, recovery, and security, plus the integration checks.
- **Both fail twice:** no go, and the task or contract is reconsidered.
- **Near miss:** no go. No extra run breaks a tie. The human owner may override the rule, but the decision says it is an override and why.

After a no go, the **manual handoff** is the fallback. Testing T3 Code again later is a new comparison.
