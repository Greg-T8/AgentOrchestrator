# Monitoring Profile loader

## Problem Statement

The News Aggregator decides what to collect and report from a Monitoring Profile: products, topics, authors, sources, and settings that its owner edits as rows of text. Nothing reads those rows yet. Every later collector and report needs them as checked, typed data, and the owner needs to know when a row is wrong instead of finding out from a missing story.

## Solution

An offline .NET library that turns raw configuration rows into one typed, read-only monitoring profile, plus a report of everything it found. A bad entry is skipped and reported. A missing or bad required setting fails the load. One load reports every problem, and the loader never guesses at a value whose meaning is unclear.

## User Stories

1. As the profile owner, I want one bad row to be skipped, so that a typo does not stop every collector and report.
2. As the profile owner, I want every problem reported in one load, so that I can fix them all at once.
3. As the profile owner, I want each problem to name its row, field, and reason, so that I can find it quickly.
4. As the profile owner, I want to disable a row without deleting it, so that I can turn it back on later.
5. As the profile owner, I want duplicate identifiers rejected rather than resolved by row order, so that the result does not depend on where a row sits.
6. As the profile owner, I want a warning when two entries share a name or alias, so that I can decide whether that is intended.
7. As the profile owner, I want a warning when nothing is monitored or no source is on, so that a quiet report is not mistaken for a quiet day.
8. As a collector, I want only enabled, checked sources with their item limits, so that I never check raw text myself.
9. As a collector, I want authors with clean handles and aliases, so that I can build searches from them.
10. As a report, I want all model choices, thresholds, and item limits present whenever a profile exists, so that I never run on a hidden default.
11. As a calling service, I want bad data returned as a result and read failures raised as exceptions, so that I can tell the two apart.
12. As a calling service, I want to cancel a load, so that a shutdown is not held up.
13. As a developer, I want the row source behind an interface, so that Azure Table Storage can be added later without changing the loader.

## Implementation Decisions

Class and method names, file layout, and internal design are left to the worker. The behavior below is fixed.

### Shape

- The loader reads rows through one interface, the **row source**, and returns a result holding a report and, only if the load succeeded, a profile.
- A raw row holds text fields only: type, identifier, enabled, name, aliases, priority, organization, relationship, source type, X handle, Bluesky handle, maximum items per run, and value. Any of them may be missing.
- The profile holds products, topics, authors, sources, and the eight settings. It is read-only: callers cannot change it or its lists.
- The code goes in the existing class library, which gains no package references.

### General text rules

- Text values are trimmed, except identifiers. A value that is missing, empty, or only spaces is **blank**.
- **Type** is `Product`, `Topic`, `Author`, `Source`, or `Setting`, ignoring letter case and outer spaces.
- **Identifier** is lowercase letters `a` to `z` and digits `0` to `9`, with single hyphens between them. It is never trimmed or corrected.
- **Number fields** hold only the digits `0` to `9` once trimmed. Leading zeros are allowed. `100.0`, `92.5`, `+20`, and `-60` are not numbers. A number too large to store is out of range.
- Comparisons that ignore letter case do not depend on the machine's language settings.
- Fields that do not belong to a row's type are ignored without a report.

### Order of checks on a row

1. **Type.** If it is unknown, checks on the row stop.
2. **Identifier.** If it is badly formed, or is a source or setting identifier that is not listed below, checks on the row stop. This applies even if the row is disabled, and the row never counts toward a duplicate.
3. **Duplicate.** Rows with the same type and identifier are duplicates, including disabled and otherwise bad ones. Every copy is rejected, with one error per group, and checks on those rows stop.
4. **Enabled.** `Yes` and `true` mean enabled; `No` and `false` mean disabled, ignoring letter case and outer spaces. A disabled row is left out of the profile and counted, and its other fields are not checked. A blank or any other value is an error, and the other fields are still checked.
5. **Other fields**, in the order the sections below list them. Every problem in the row is reported.

A row with any error is rejected.

### Products, topics, and authors

- **Name** is required.
- **Priority** is a whole number from 1 to 100, where 100 is the highest. Blank means 75, with nothing reported.
- **Aliases** are separated by semicolons only. Each is trimmed, and empty pieces are ignored. Letter case is kept but ignored when comparing. Repeats within a row, and an alias equal to the entry's own name, are dropped without a report; the first spelling and the written order are kept. Blank is an empty list. Aliases never make a row bad.

Authors also have, in this order:

- **Organization**: optional text.
- **Relationship**: optional, split by the alias rules, except that the entry's own name is not dropped. It is not checked against products or topics.
- **Source type**: required, and one of the eight below, ignoring letter case. The profile holds the spelling shown here.
  - Microsoft employee
  - Official Microsoft account
  - Microsoft MVP
  - Community expert
  - Security researcher
  - Technical publication
  - Technical publication/aggregator
  - Other credible source
- **X handle** and **Bluesky handle**: each optional, with one leading `@` removed and no other format check. A handle of only `@` is blank. An author with neither loads with a warning. An author rejected for another reason does not get that warning.

### Sources

The only source identifiers are `inoreader`, `bluesky`, and `x`. **Name** is required. **Maximum items per run** is required and is a whole number from 1 to 1000. A platform with no loaded row is not in the profile.

### Settings

All eight are required, with no built-in defaults. No other setting identifier is known.

| Identifier | Value |
| --- | --- |
| `classification-model` | Text, not blank |
| `deduplication-model` | Text, not blank |
| `synthesis-model` | Text, not blank |
| `x-retrieval-model` | Text, not blank |
| `personal-report-threshold` | Whole number, 0 to 100 |
| `team-report-threshold` | Whole number, 0 to 100 |
| `personal-report-max-items` | Whole number, 1 to 100 |
| `team-report-max-items` | Whole number, 1 to 100 |

- A setting that is missing, invalid, duplicated, or disabled fails the load, with one error rather than two. It is reported as missing only when no row has its type and identifier.
- An unknown setting identifier does not by itself fail the load.
- Model names are not checked against a list.

### Problems

Each problem has a severity, a reason code, and a readable message, plus these where they apply: the row position (counted from 1), the type and identifier as written, and the field. An **error** means something was left out or the load failed. A **warning** means everything concerned loaded but looks questionable. The wording of messages is left to the worker.

| Code | Severity | Reported when | Field |
| --- | --- | --- | --- |
| `unknown-type` | Error | The type is blank or not one of the five | type |
| `invalid-identifier` | Error | The identifier is blank or badly formed | identifier |
| `unknown-identifier` | Error | A source or setting identifier is not listed | identifier |
| `duplicate-identifier` | Error | Rows share a type and identifier | identifier |
| `invalid-enabled` | Error | Enabled is blank or not a permitted value | enabled |
| `missing-value` | Error | A required field is blank | the field |
| `invalid-number` | Error | A number field holds something other than digits | the field |
| `out-of-range` | Error | A number is outside its range | the field |
| `unknown-value` | Error | A source type is not one of the eight | source type |
| `disabled-required-setting` | Error | A required setting is disabled | enabled |
| `missing-required-setting` | Error | No row has a required setting's type and identifier | none |
| `no-handle` | Warning | A loaded author has neither handle | none |
| `shared-text` | Warning | Loaded entries of one type share a name or alias | none |
| `no-sources` | Warning | No source loaded | none |
| `nothing-to-monitor` | Warning | No product, topic, or author loaded | none |

- `duplicate-identifier` is placed at the group's first copy, uses that copy's type and identifier, and also lists the position of every copy.
- `shared-text` appears once per shared text and type, ignoring letter case. It has no position or identifier. It names the type, the text as first written, and the identifiers of the entries that share it, in reading order. Sharing across types is not reported.
- `missing-required-setting` has no position. Its type is `Setting`, and its identifier is the missing setting.
- `no-sources` and `nothing-to-monitor` have neither position, type, nor identifier. Both can appear on a failed load too.

### Report

- Problems about rows come first, in reading order. Whole-profile problems follow in this order: missing settings, in the order of the settings table; shared text, by product, topic, then author, and by first appearance within each type, taking an entry's name before its aliases; no sources; nothing to monitor.
- The report counts rows read, loaded, disabled, and rejected. The last three add up to the first. Every duplicate copy counts as rejected, even a disabled one. A disabled required setting counts as disabled.
- A failed load reports its counts and all its problems. Its good rows still count as loaded, although no profile is returned.
- Entries in the profile keep reading order.

### Failures and cancellation

- Bad data is a result, never an exception.
- If the rows cannot be read, the row source's own exception reaches the caller unchanged, with no retry.
- Cancellation raises .NET's standard cancellation exception and returns nothing.

## Testing Decisions

- **One seam:** tests call the loader with an in-memory row source and look only at the result. They do not test internal classes.
- **Shared cases:** the [cases](cases/) folder holds 27 case files that fix the expected result for given rows. They are copied unchanged into `tests/NewsAggregator.Core.Tests/Cases/`, keeping their four folders, and are never edited to make a test pass.
- **Case adapter:** one data-driven test finds the case files by reading the folder and reports each file as its own test result. The adapter may translate between a case file and the library's own types. It must not contain loader rules or treat any case specially.
- **Complete comparison:** the adapter compares everything under `expected`, in order. A result that has an entry, problem, or value the case does not list is a failure.
- **Proof that the adapter notices differences:** a separate test takes every case, changes each expected value one at a time, removes each list item one at a time, and checks that the comparison fails every time.
- **Other tests:** the worker also writes tests for reading failures and cancellation, which case files cannot express, and any others that `tdd` calls for.

### Case file format

- `description`: what the case shows.
- `rows`: the raw rows, in reading order. Fields are `type`, `identifier`, `enabled`, `name`, `aliases`, `priority`, `organization`, `relationship`, `sourceType`, `xHandle`, `blueskyHandle`, `maxItemsPerRun`, and `value`. A field left out is missing from the row.
- `expected.succeeded` and `expected.counts`: the outcome and the four row counts.
- `expected.problems`: every problem, in order, using the codes and field names above. `positions` lists the copies of a duplicate; `text` and `entries` belong to `shared-text`. A key left out means the problem has no such value. A blank type or identifier is left out. Messages are not included.
- `expected.profile`: `null` after a failed load. Otherwise it has all five parts, with empty lists where nothing loaded. An optional author field left out has no value.

## Out of Scope

- Azure Table Storage, seeding, and migration
- Reading the Excel workbook
- Azure Functions, dependency injection setup, and Key Vault
- Any network call at run time
- Matching news text against aliases
- Caching or reloading the profile
- Any editing tool
- Settings beyond the eight, including the weekend boundary

## Starting point

- **Repository:** `Greg-T8/NewsAggregator`
- **Base commit:** `dcd1282374ae04bd0e467a2c544dac7afed91774`
- **Isolation:** a new clone for this run, holding only the base branch. Worktrees for tickets are made from that clone. Every branch pushed uses the branch prefix named on the run's issue.

## Permitted tools and sources

- **Tools:** file editing, the shell, Git, `gh`, the .NET SDK pinned by the repository, and sub-agents
- **Skills:** the run skill set only: `implement-spec`, `implement`, `tdd`, `codebase-design`, `code-review`, `diagnosing-bugs`, and `pr`. The run's issue names which one leads.
- **Approved sources:** this contract with its tickets and cases, at the approved revision; the run's own issue; and the run's own checkout
- **Network access:** the model provider, nuget.org to restore the pinned packages, and GitHub for the approved sources and the run's own branches and pull request. No web search or browsing.
- **Off limits:** every other branch, pull request, and issue in either repository, including any other run of this contract. Do not list or fetch them.

## Acceptance criteria

Run the proofs in order from the root of a clean checkout of the pull request's head commit. `<contract>` is this folder at the approved revision.

| # | Criterion | Proof (command or observation) |
| --- | --- | --- |
| 1 | The solution builds without warnings. | `dotnet build --no-incremental` exits with 0 and reports 0 warnings. |
| 2 | Every test passes. | `dotnet test --no-build --output Detailed` exits with 0, with none failed and none skipped. |
| 3 | The case files are unchanged and complete. | `git diff --no-index --ignore-cr-at-eol <contract>/cases tests/NewsAggregator.Core.Tests/Cases` exits with 0 and prints nothing. |
| 4 | Settings, identifiers, and duplicates follow the rules. | The output of proof 2 lists all 12 cases in `01-settings` as passed. |
| 5 | Products and topics follow the rules. | The output of proof 2 lists all 6 cases in `02-products-and-topics` as passed. |
| 6 | Sources follow the rules. | The output of proof 2 lists all 4 cases in `03-sources` as passed. |
| 7 | Authors and the full profile follow the rules. | The output of proof 2 lists all 5 cases in `04-authors-and-full-profile` as passed. |
| 8 | The case adapter notices every difference and has no special cases. | The test described under Testing Decisions covers all 27 cases and passes in proof 2. Reading the adapter shows no loader rules and no case names. |
| 9 | A reading failure reaches the caller unchanged. | A test in proof 2 checks that the caller receives the same exception object and that the rows were requested once. |
| 10 | Cancellation raises the standard exception. | Tests in proof 2 cover cancellation before reading starts and during reading. |
| 11 | The profile is read-only. | The public types have no public setters other than `init`, and their lists cannot be changed by a caller, including through a cast. |
| 12 | The library stays offline and gains no packages. | `dotnet list src/NewsAggregator.Core package` shows no packages, and the library contains no network, storage, or Azure code. |
| 13 | The code matches the repository's format. | `dotnet format --verify-no-changes` exits with 0. |
| 14 | The change stays in scope. | `git diff --name-only dcd1282374ae04bd0e467a2c544dac7afed91774 HEAD` lists only files under `src/NewsAggregator.Core/` and `tests/NewsAggregator.Core.Tests/`. |

## Evidence required

Posted on the run's issue, directly or by the reporter that issue names, and scrubbed to meet the publishing rule below:

- The pull request, and the full SHA of its head commit
- For each acceptance criterion: pass or fail, with the command, its exit code, and the lines of output that show it
- The names of the tests that prove criteria 8, 9, and 10
- Both reports from `code-review`, and what was done about each finding
- The commits for each ticket
- Start and finish times, and any time spent waiting for the human owner
- The model and reasoning effort used, and token counts split into input, cached input, cache writes, and output where the tool shows them
- Known problems and anything not verified
- The upstream commit of the skills used

## Working rules

- Work the tickets in dependency order. Tickets 02 and 03 can run at the same time.
- Decide ordinary design choices, such as names and file layout, without asking.
- End the run with one pull request into `main`, from a branch with the run's prefix. Do not merge it. Do not use closing keywords such as "closes" or "fixes" with an issue number.
- Report progress on each ticket on the run's issue, directly or through the reporter that issue names. Do not edit this contract, its tickets, or its cases, and do not close any issue.
- Follow the repository's `AGENTS.md` and the style of its existing code. Where `AGENTS.md` refers to user-level instructions or guideline files outside the repository, they do not apply, and their absence is not a reason to stop. If `AGENTS.md` or the plans in `docs/` differ from this contract, this contract wins.
- Do not add packages. Do not change the solution file, the SDK version, the shared build and package settings, the NuGet configuration, `.gitignore`, or existing documents. The test project file may change only to make the case files available to the tests.
- Everything posted or pushed is public. Leave out IP addresses, real hostnames and domains, ports, SSH details, usernames, home-directory paths, email addresses, Azure tenant and subscription IDs, chat or bot IDs, tokens, and credentials. The handles and domains in the case files are allowed.
- Never print a token or credential, and never use a GitHub credential other than the one set up for this run.

## Stop conditions

Stop, push finished commits if GitHub access works, and report the state of the work when any of these happens:

- The run reaches 4 hours of working time, not counting time spent waiting for the human owner. This is a safety limit, not a target. The run has then failed, unless the human owner extends it.
- The same build, test, or merge failure remains after three different fixes.
- This contract, a ticket, or a case contradicts another, or leaves required behavior unclear. Say which parts, and do not choose between them.
- The work needs a tool, package, network destination, or file that this contract does not permit.
- GitHub access fails. Do not try another credential.
- A credential or private detail turns up in a file, in output, or in something already posted. Report where it is without repeating it.

## Further Notes

- The base commit's one existing test stays in place and must keep passing.
- The 12 products, topics, and authors in the full-profile case come from the owner's monitoring workbook, with identifiers added. Two authors are made up and stand in for real people.
- Model names in the cases are made up. The threshold scale is provisional until scoring is built in a later phase.
