# Retain authoritative task ownership in Hermes

Hermes keeps authoritative delegated task status and references to source evidence, distinguishing approval, execution, review, human acceptance, and failure by mapping those logical stages to verified native Kanban states. Approved evidence stays in its execution environment or project repository, and milestone evidence goes in the master tracker; worker results do not close tasks. Rework requires approval, and a failed or uncertain execution requires evidence that it stopped and that its worktree and artifacts were reconciled before an approved retry.

Source: tracker decisions DEC-10 and DEC-16.
