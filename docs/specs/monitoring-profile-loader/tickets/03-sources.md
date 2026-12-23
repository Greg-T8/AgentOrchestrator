# 03: Sources

**What to build:** rows for the three collection platforms load into the profile with their names and item limits. Unknown platforms and bad limits are reported.

**Blocked by:** 01 (Load settings end to end).

**Status:** ready-for-agent

- [ ] The `03-sources` case files are copied unchanged, and all 4 pass.
- [ ] Earlier cases still pass, and the adapter's own test covers the new cases.
- [ ] Build, tests, and `dotnet format --verify-no-changes` pass.

This ticket can run at the same time as 02. Neither depends on the other's code, but both add to the loader and the case adapter, so expect to merge.
