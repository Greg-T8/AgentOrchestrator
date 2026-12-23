# 01: Load settings end to end

**What to build:** a caller hands the loader a row source and gets back a report and, if all eight settings are good, a read-only profile. This ticket sets up the whole path: reading rows, checking type, identifier, duplicates, and enabled, loading settings, counting rows, reporting problems, and running the shared case files. The profile already has its product, topic, author, and source lists, which stay empty until later tickets fill them.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] The `01-settings` case files are copied unchanged, and all 12 pass.
- [ ] Each case file is reported as its own test result, found by reading the folder.
- [ ] The case adapter compares everything under `expected`, and a test proves that it notices every changed value and removed list item in every case present.
- [ ] A reading failure reaches the caller as the same exception, and the rows are requested once.
- [ ] Cancellation before and during reading raises .NET's standard cancellation exception.
- [ ] The profile and its lists cannot be changed by a caller.
- [ ] Build, tests, and `dotnet format --verify-no-changes` pass.

Later tickets add the other types. No case in this ticket has a well-formed product, topic, author, or source row, so how those rows behave until then does not matter.
