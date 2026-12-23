# Keep coding execution integration optional

Keep task ownership and approval gates outside the coding execution layer ([ADR 0009](0009-github-issues-as-task-owner.md)), and compare T3 Code with the baseline run ([ADR 0010](0010-hermes-only-baseline-for-the-t3-comparison.md)) on the same bounded task, prioritizing manual intervention and execution visibility. Define benchmark criteria and acceptable regressions before testing. Adopt T3 Code only after measurable improvement, no material regression in security, correctness, reliability, or cost, and successful private authenticated integration checks, listed in [t3-code-handoff.md](../agents/t3-code-handoff.md#connection-checks). If qualification fails, permit a separately approved manual handoff after readiness gates pass, without claiming automated integration.

Source: tracker decisions DEC-11 and DEC-15.
