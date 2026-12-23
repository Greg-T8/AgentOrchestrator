# GitHub issues as task owner

GitHub issues in this public repository are the task owner for the trial: they hold each delegated task's identity, approval status, reference to the approved specification revision, lifecycle, evidence references, and human acceptance, and Hermes Kanban is retired. The trial is meant to be followed in public, and the Kanban board is visible only on the Hermes VM. Hermes keeps scheduled work, memory, and messaging.

## Considered Options

- **Hermes Kanban as task owner** (the original decision, DEC-10 and DEC-16): dropped because the board is private and needed its own lifecycle qualification before the pilot.
- **GitHub for tracking, Kanban for dispatch**: rejected because two systems of record for one task invite the duplicate ownership the earlier decisions warned against.

## Consequences

- The review, rework, and failure-recovery readiness gate (KB-04) is redefined for issues rather than Kanban states.
- Hermes needs credentialed access to this repository's issues, which is a new boundary under ADR 0006.
- Evidence attached to issues is public and falls under the publishing rule in AGENTS.md.
- The original tracker spreadsheet and step-by-step implementation guide are frozen as private archives from December 23, 2026, and are not rewritten here. ADRs hold the reasons, `docs/agents/` the procedures, and issues the steps and gates. IDs from those archives, such as KB-04 and DEC-06, remain only as historical references; new files and issues do not use them as live identifiers.
