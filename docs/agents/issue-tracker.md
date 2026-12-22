# Issue tracker: GitHub

Issues on `Greg-T8/AgentOrchestrator` are the **task owner** for this trial ([ADR 0009](../adr/0009-github-issues-as-task-owner.md)): they hold planning decisions and delegated execution tasks alike. Use the `gh` CLI, scoped to the `Greg-T8` account as [AGENTS.md](../../AGENTS.md) describes. Everything written to an issue is public; the publishing rule in AGENTS.md applies to bodies and comments.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,labels` with `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterward.
- **Blocking**: GitHub's native issue dependencies, which render in the GitHub UI. Add an edge with `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>`. A ticket is unblocked when every blocker is closed.
- **Count open blockers**: `gh api repos/Greg-T8/AgentOrchestrator/issues/<n> --jq .issue_dependencies_summary.blocked_by` (open blockers only; 0 means startable).
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Apply or remove labels**: `gh issue edit <number> --add-label "..."` or `--remove-label "..."`.
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labeled `wayfinder:map`, holding the Destination, Notes, Decisions so far, Not yet specified, and Out of scope sections.
- **Child ticket**: a sub-issue of the map, labeled `wayfinder:<type>` (`research`, `prototype`, `grilling`, or `task`) and nothing else. Once claimed, the ticket is assigned to the driving dev.
- **Frontier query**: the map's open sub-issues with no assignee and no open blocker, in map order; the first wins. `gh api --paginate repos/Greg-T8/AgentOrchestrator/issues/<map>/sub_issues --jq '.[] | select(.state == "open" and (.assignees | length) == 0 and .issue_dependencies_summary.blocked_by == 0) | "#\(.number) \(.title)"'`.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist and link) to the map's Decisions so far.

## Execution tasks

How an issue carries a delegated task's **task handoff contract** and lifecycle (approval, execution, review, **human acceptance**, failure) is an open decision on the map. Until it is settled, open no execution-task issues.

## Views

Saved issue searches, the project board, and how to keep the project in step with issues: [tracker-views.md](tracker-views.md).
