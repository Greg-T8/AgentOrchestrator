# 02: Products and topics

**What to build:** product and topic rows load into the profile with their names, priorities, and aliases. Bad rows are skipped and reported, and entries of one type that share a name or alias load with a warning.

**Blocked by:** 01 (Load settings end to end).

**Status:** ready-for-agent

- [ ] The `02-products-and-topics` case files are copied unchanged, and all 6 pass.
- [ ] Earlier cases still pass, and the adapter's own test covers the new cases.
- [ ] Build, tests, and `dotnet format --verify-no-changes` pass.

This ticket can run at the same time as 03. Neither depends on the other's code, but both add to the loader and the case adapter, so expect to merge.
