# <Task name>

<!--
Task handoff contract. `to-spec` writes it to docs/specs/<task-slug>/spec.md, and `to-tickets` writes
the tickets beside it in docs/specs/<task-slug>/tickets/<NN>-<slug>.md. One commit SHA covers both.
Fill in every section. A contract with a missing section is not ready for approval.
Do not name the coding tool here: each run's issue names it.
This file is public; follow the publishing rule in AGENTS.md.
-->

## Problem Statement

<The problem, from the user's perspective.>

## Solution

<The outcome, from the user's perspective.>

## User Stories

1. As a <actor>, I want <feature>, so that <benefit>.

## Implementation Decisions

- <Modules, interfaces, and technical decisions already made. No file paths or code snippets.>

## Testing Decisions

- <What to test, at which seams, and any similar tests to follow>

## Out of Scope

- <item>

## Starting point

- **Repository:** <owner/name>
- **Base commit:** <full SHA>
- **Isolation:** <how the working directory is kept separate, for example a new clone per run holding only the base branch>

## Permitted tools and sources

- **Tools:** <what the worker may use>
- **Skills:** <the run skill set in docs/agents/workflow-skills.md, or another named list>
- **Approved sources:** <what the worker may read, including this contract and its tickets>
- **Network access:** <none, or the permitted destinations>
- **Off limits:** <for a task with more than one run: the other runs' branches, pull requests, and issues>

## Acceptance criteria

| Criterion | Proof (command or observation) |
| --- | --- |
| <checkable statement> | <what shows it is met> |

## Evidence required

- <What the worker posts on the run's issue, scrubbed to meet the publishing rule>
- The upstream commit of the skills used

## Working rules

- Report ticket progress on the run's issue. Do not edit this contract or its tickets, and do not close any issue.
- <Any other rule the worker needs, stated in full: it may not see this repository's AGENTS.md>

## Stop conditions

- <When the worker must stop and ask, including any time or cost limit>

## Further Notes

<Anything else, or "None".>
