# Separate Azure specialist responsibilities

Use a dedicated Azure specialist profile on the existing self-hosted Hermes instance, with no access to authenticated Azure sessions or cloud credentials, and verify effective technical isolation before any specialist task executes. If isolation cannot be verified, block specialist execution and use approved manual research instead. Additional infrastructure requires separate justification and approval, because profile instructions and memory are not security boundaries.

The boundary and its isolation test are in [ADR 0015](0015-separate-os-user-for-the-azure-specialist.md).

Source: tracker decision DEC-04.
