# Separate Azure specialist responsibilities

Use a dedicated Azure specialist profile on the existing self-hosted Hermes instance, with no access to authenticated Azure sessions or cloud credentials, and verify effective technical isolation before any specialist task executes. If isolation cannot be verified, block specialist execution and use approved manual research instead. Additional infrastructure requires separate justification and approval, because profile instructions and memory are not security boundaries.

The boundary and its isolation test are in [ADR 0015](0015-separate-os-user-for-the-azure-specialist.md).

Whichever agent or profile does the work, each Azure write, Terraform `apply`, `destroy`, or `import`, credential change, or destructive action needs its own **approval gate**. Approval of a **task handoff contract** does not cover these unless the human owner approves the specific action. `terraform test` can create real resources, so it falls under the same rule unless it is limited to mocked providers or plan-only runs.

Source: tracker decisions DEC-03 and DEC-04.
