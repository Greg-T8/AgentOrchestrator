# Upstream workflow skills in both pilot runs

The trial uses Matt Pocock's engineering skills unmodified, straight from [mattpocock/skills](https://github.com/mattpocock/skills), and always the latest version. Planning happens once, in Claude Code with the human owner: `grilling`, `domain-modeling`, `to-spec`, and `to-tickets` produce one approved specification revision. Both pilot runs then work from it with the same seven skills, led by `implement-spec`, so that a difference in results comes from the coding execution layer rather than from the skills. The skill list, setup, and practice task are in [workflow-skills.md](../agents/workflow-skills.md).

## Considered Options

- **The whole workflow in Hermes as well**: rejected because both runs start from the same approved contract, so planning in Hermes adds work the comparison does not measure.
- **Each tool's own built-in skills**: rejected because a better result could come from a skill rather than from T3 Code.
- **Agent-Toolkit's repackaged copy**: rejected because it lags behind upstream, adds an adapter, and leaves out the skills used inside a run.
- **One commit pinned for the whole trial**: rejected by the human owner in favor of always using the latest. Updating both machines together just before two back-to-back runs keeps the versions equal, and each run records its commit.
- **Hermes's own skill installer**: rejected because Hermes can edit the installed copies. A read-only Git clone prevents that and gives the exact commit.
- **Tickets as GitHub issues**: rejected because two runs cannot both work and close one set of issues, and issue text can change after approval.

## Consequences

- Upstream changes reach the trial without review, and Hermes's security scan does not appear to cover external skill folders. This is the same trust already placed in the skills on the workstation.
- Hermes has no tool with the name the skills use to load one another, and it runs sub-agents in the background. A coding tool therefore qualifies by passing a practice task, not by documentation. If either side fails with `implement-spec`, both runs use `implement`.
- The pilot task must be large enough for two to four tickets, or `implement-spec` has nothing to coordinate.
- If the second run slips past an update, a change to the skills it uses is recorded as a known difference.
