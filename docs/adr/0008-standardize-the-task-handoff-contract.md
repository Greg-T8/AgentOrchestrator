# Standardize the task handoff contract

Use one execution-platform-independent task handoff contract for automated and manual execution, with the task owner ([ADR 0009](0009-github-issues-as-task-owner.md)) holding authoritative task identity, approval status, and a reference to the approved version-controlled specification. Preserve scope, working directory, permitted tools and sources, acceptance criteria, and evidence requirements, so changing workers does not change the authorized task. Approval covers one exact revision: any edit to the contract that a run is to use, not only a material scope change, needs a new approval and a new run ([ADR 0011](0011-run-lifecycle-on-issues.md)), so nobody has to judge what counts as material. Ordinary implementation choices within scope remain delegated.

Source: tracker decision DEC-17.
