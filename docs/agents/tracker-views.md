# Tracker views

Two surfaces show the same issues in `Greg-T8/AgentOrchestrator`:

- **Issue list views**: saved searches on the Issues tab. No setup; good for "what can I pick up".
- **The project**: [Agent Orchestration trial](https://github.com/users/Greg-T8/projects/8) (`Greg-T8` project 8, public, linked to this repository), for fields, grouping, and the dependency chain.

## Issue list views

| View | Query |
| --- | --- |
| Frontier: open, unblocked, unclaimed | [`is:issue state:open -is:blocked -label:wayfinder:map no:assignee`](https://github.com/Greg-T8/AgentOrchestrator/issues?q=is%3Aissue+state%3Aopen+-is%3Ablocked+-label%3Awayfinder%3Amap+no%3Aassignee) |
| Blocked: waiting on another issue | [`is:issue state:open is:blocked`](https://github.com/Greg-T8/AgentOrchestrator/issues?q=is%3Aissue+state%3Aopen+is%3Ablocked) |
| Critical path: open issues that block others | [`is:issue state:open is:blocking`](https://github.com/Greg-T8/AgentOrchestrator/issues?q=is%3Aissue+state%3Aopen+is%3Ablocking) |
| Open decisions: grilling tickets | [`is:issue state:open label:wayfinder:grilling`](https://github.com/Greg-T8/AgentOrchestrator/issues?q=is%3Aissue+state%3Aopen+label%3Awayfinder%3Agrilling) |
| Decided: closed tickets | [`is:issue state:closed sort:updated-desc`](https://github.com/Greg-T8/AgentOrchestrator/issues?q=is%3Aissue+state%3Aclosed+sort%3Aupdated-desc) |

The dependency qualifiers (`is:blocked`, `is:blocking`) read GitHub's native issue dependencies, so they stay correct without upkeep.

## The project

### Fields

| Field | Use |
| --- | --- |
| Status | `Blocked`, `Ready`, `In Progress`, `Done`: the manual mirror of dependency and claim state |
| Area | Trial, Hermes, T3 Code, Task ownership, Pilot, Skills, Azure specialist, Docs & ADRs |
| Work type | Map, Research, Grilling, Prototype, Task: the `wayfinder:<type>` label as a groupable field |
| Blocked by / Unblocks | Plain-text copy of the native dependencies, so the chain reads in a table |

### Views

| View | Layout | Shows |
| --- | --- | --- |
| All work | Table | Everything |
| Frontier | Table | `status:Ready no:assignee` |
| Board | Board | Columns by Status, map excluded |
| Blocked | Table | `status:Blocked`, with blockers |
| By area | Table | Open work; group by **Area** in the view menu |
| Dependency chain | Table | Parent issue, sub-issue progress, Blocked by, Unblocks |
| Decisions made | Table | `status:Done`, with close date |

Grouping and sorting are not settable through the API; set them once in the view menu and GitHub keeps them.

### Keeping it current

Whenever an issue is created, claimed, blocked, unblocked, or closed, update its project item in the same session:

```bash
gh project item-add 8 --owner Greg-T8 --url <issue-url>
gh project item-list 8 --owner Greg-T8 --format json
gh project item-edit --id <item-id> --project-id <project-id> --field-id <field-id> --single-select-option-id <option-id>
```

When a ticket closes, move each ticket it unblocks from `Blocked` to `Ready` once that ticket has no open blocker left. New issues are added automatically only if the project's **Auto-add to project** workflow is on (Project, then the menu, then Workflows).
