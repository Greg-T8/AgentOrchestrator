# Centralize shared skill governance

Maintain Agent-Toolkit as the authoritative source of the shared skills the human owner writes or modifies, extending its existing packaging workflow to produce approved, versioned, platform-compatible releases rather than distributing live development changes. Qualify every release on each intended agent platform, and keep release provenance and rollback to preserve reproducibility.

Unmodified third-party skills come from their own repository instead. The workflow skills used in the pilot follow [ADR 0014](0014-upstream-workflow-skills-in-both-pilot-runs.md), which takes the latest version and repeats qualification only when a skill used in a run changes. Any other third-party skill is still reviewed before activation.

Source: tracker decision DEC-08, amended by ADR 0014.
