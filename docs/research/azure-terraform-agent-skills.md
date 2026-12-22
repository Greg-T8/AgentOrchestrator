# Azure and Terraform agent skills for an AVM-first specialist

Research for issue #5. Question: which skills from [Microsoft Azure Agent Skills](https://github.com/MicrosoftDocs/Agent-Skills) and [HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills) fit the Azure specialist profile, and what does each one require? The profile has no credentials and selects Azure Verified Modules (AVM) first ([ADR 0003](../adr/0003-separate-azure-specialist-responsibilities.md)). Requirements covered: license, upstream revision, scripts, network access, file writes, and platform compatibility. Under [ADR 0004](../adr/0004-centralize-shared-skill-governance.md), any skill named here still goes through Agent-Toolkit review and **platform qualification** before activation. This document is input to that review, not an approval.

Researched 2026-12-22. All sources are primary: the upstream repositories read at the commits pinned below, HashiCorp and AVM documentation, and the public Terraform Registry API.

## Pinned upstream revisions

| Source | Commit | Commit date | License |
| --- | --- | --- | --- |
| MicrosoftDocs/Agent-Skills (`main`) | `245898aba94172cac5b2853283b207299ad8dd01` | 2026-12-21 | Docs CC-BY-4.0, code MIT |
| hashicorp/agent-skills (`main`) | `5e30fa5c867ba6777c37e4206babfd08049c396f` | 2026-11-04 | MPL-2.0 |
| Azure/Azure-Verified-Modules (`main`, docs site source) | `705bea75cd5ef289c663d81b0591ff5858c4fbba` | 2026-12 | MIT |
| MicrosoftDocs/mcp (Learn MCP server docs) | `866ce7dc865ce2097309b0e400c8b83502674d5f` | 2026-12 | CC-BY-4.0 |
| NousResearch/hermes-agent (skills docs) | `1d5389da9a17a8adf609eab00cec08f847bf54ea` | 2026-12 | MIT |

Licenses:

- Microsoft uses a dual license: "Documentation content: Creative Commons Attribution 4.0 … Code: MIT License" (Agent-Skills `README.md`, License section; `LICENSE` and `LICENSE-CODE`). The skills are Markdown, so CC-BY-4.0 attribution applies when they are redistributed through Agent-Toolkit.
- HashiCorp uses MPL-2.0 (`LICENSE`, `plugins/terraform/.claude-plugin/plugin.json`). Modified files must stay under MPL-2.0 and remain available as source.

## Shortlist

### Microsoft Azure Agent Skills

All 193+ Microsoft skills share one generated structure (`generator: "docs2skills/1.0.0"` in the frontmatter). Each skill is a category index of Microsoft Learn links with line ranges, sometimes with a few sibling reference `.md` files. The tree has **no scripts**: no `.sh`, `.py`, `.ps1`, or `.js` files under `skills/`. Each skill states its network requirement in its frontmatter: `compatibility: Requires network access. Uses mcp_microsoftdocs:microsoft_docs_fetch or fetch_webpage to retrieve documentation.` The skills write no files.

| Skill | Last changed in commit | `generated_at` | Fit for the profile |
| --- | --- | --- | --- |
| `azure-functions` | `245898ab…` (2026-12-21) | 2026-12-20 | **Strong.** Links Flex Consumption hosting (`flex-consumption-plan`, `flex-consumption-how-to`, site updates, rollback, migration from Consumption) and a Terraform quickstart. Its managed identity coverage is limited to SQL bindings. |
| `azure-table-storage` | `4b93b1c4…` (2026-12-15) | 2026-11-01 | **Strong.** Covers key design, Entra ID/RBAC data access, and metrics and logs. Its only "coding" section is PowerShell data operations. |
| `azure-key-vault` | `245898ab…` (2026-12-21) | 2026-12-20 | **Strong.** Covers security, limits, and private endpoints, and links a Terraform key quickstart. |
| `azure-monitor` | `245898ab…` (2026-12-21) | 2026-12-20 | **Strong.** Covers Log Analytics, Application Insights, and alerts. |
| `azure-rbac` | `9b16b5c7…` (2026-11-09) | 2026-11-08 | **Useful.** This is the nearest thing to a managed identity skill (role assignment scopes, least privilege). |
| `azure-security` | `245898ab…` (2026-12-21) | 2026-12-20 | **Useful.** Covers general workload security and Key Vault/HSM. Defender for Cloud is a separate skill and outside this scope. |
| `azure-well-architected` | `245898ab…` (2026-12-21) | 2026-12-20 | Optional. Covers WAF service guides and checklists for design reviews. |

Notes:

- **No managed identity or Entra ID skill exists.** The catalog's Identity category holds only `azure-active-directory-b2c` and `azure-rbac` (`docs/CATALOG.md`). Managed identity guidance is spread across `azure-functions` and `azure-rbac`.
- **Upstream changes are frequent and generated.** Five of the seven shortlisted skills changed in the most recent commit. Pin a commit SHA per Agent-Toolkit release rather than tracking `main`. Each skill also tells the agent to "suggest the user pull the latest version" once `generated_at` is more than three months old (`azure-table-storage/SKILL.md`, "How to Use This Skill"). A pinned release will trigger that prompt after three months, so the release cadence should account for it.
- **Network access is required by design.** The skill body holds links, not content. The preferred fetch path is the Microsoft Learn MCP server at `https://learn.microsoft.com/api/mcp`, which is "Free… No key needed… No API keys, no logins, no sign-ups required" (MicrosoftDocs/mcp `README.md`). Its tools are `microsoft_docs_search`, `microsoft_docs_fetch`, and `microsoft_code_sample_search`. These calls are unauthenticated, outbound, and read-only, which fits a credential-free profile, but the data boundary ([ADR 0006](../adr/0006-restrict-initial-orchestration-data.md)) must list `learn.microsoft.com` as an **approved source**.
- **Tool names assume other harnesses.** The skills tell the agent to use `read_file` with line ranges and `mcp_microsoftdocs:microsoft_docs_fetch` or `fetch_webpage`. Hermes Agent supports MCP servers (`guides/use-mcp-with-hermes.md`) and has its own web and file tools, so these names need mapping during Hermes qualification. Claude Code and Codex are first-class targets: the repo ships `.claude-plugin/` and `.codex-plugin/` manifests (Agent-Skills `README.md`).

### HashiCorp Agent Skills

The three requested skills share commit `4451ceca5456e79cc776efee96a744f7ac96e5bf` (2026-08-10) as their last change. All three have `lifecycle-status: active` (`SKILLS.md`).

| Skill | Scripts | Network | File writes | Fit |
| --- | --- | --- | --- | --- |
| `terraform-style-guide` | None | None in the skill. Its `terraform validate` step needs `terraform init`, which downloads providers and modules. | Generates `.tf` files. `terraform fmt -recursive` rewrites files in place. | **Strong**, with caveats (see below) |
| `terraform-test` | None | `terraform test` needs initialized providers. Credential-free only with mocks (see risks). | Writes `.tftest.hcl` files | **Strong, if restricted to mock providers** |
| `azure-verified-modules` | None | None in the skill | Guides module authoring | **Partial.** It is an authoring and certification checklist, not a consumption guide (see the next section). |

Caveats:

- `terraform-style-guide` carries a sibling `SECURITY.md` with its own frontmatter (`name: terraform-style-guide-security`). `SKILL.md` refers to it ("Refer to SECURITY.md"). Its examples are AWS-centric: an S3 bucket, `aws` provider pinning, and `default_tags`. Its "Use the latest major version of each provider" advice conflicts with AVM's provider window of azurerm `>= 4.0, < 5.0` and azapi `>= 2.0, < 3.0` (`azure-verified-modules/SKILL.md`, TFFR3). For Azure work, AVM rules should take precedence.
- The HashiCorp skills carry no `platforms` field and no Hermes-specific metadata. Hermes loads a skill on all platforms when `platforms` is omitted (Hermes `user-guide/features/skills.md`, "Platform-Specific Skills"). HashiCorp's support matrix covers specific Anthropic and OpenAI model versions and calls anything outside it "unsupported or unevaluated, not necessarily incompatible" (`SUPPORTED_MODELS.md`). Hermes is not mentioned.
- Claude Code and Codex install the skills through `plugins/terraform/.claude-plugin/` and `.codex-plugin/`. A single skill can be installed with `npx skills add hashicorp/agent-skills/plugins/terraform/skills/<name>` (`README.md`).

### Authoring AVM modules versus consuming them

HashiCorp's `azure-verified-modules` skill states its own scope: "Azure Verified Modules (AVM) requirements and best practices for developing certified Azure Terraform modules. Use when creating or reviewing Azure modules that need AVM certification." It encodes 37 requirements (21 MUST, 14 SHOULD, 2 MAY; "Summary Statistics"), including:

- GitHub branch protection rules for module repositories (TFNFR3)
- terraform-docs generation (TFNFR2)
- the test toolchain: `terraform test`, terrafmt, Checkov, tflint, and optionally Go (TFNFR5)
- setting `prevent_deletion_if_contains_resources = false` "in test provider configurations" (TFNFR36), which assumes tests run against real subscriptions

Only a few rules carry over to consuming published modules:

- Reference modules from the registry with a pinned version, and never use git sources (TFFR1).
- Stay within the provider version window (TFFR3).

**Neither repository has a skill for selecting and consuming published AVM modules.** GitHub code search over MicrosoftDocs/Agent-Skills found no skill that mentions "verified modules". The only hit was a product CSV outside `skills/`. That gap is the AVM selection approach described in the next section.

## What a read-only AVM selection approach needs from the quickstart

The [AVM Terraform quickstart](https://azure.github.io/Azure-Verified-Modules/usage/quickstart/terraform/) (`docs/content/usage/quickstart/terraform.md`) splits into a read-only half and a credentialed half.

**Read-only (fits the specialist):**

1. **Discovery.** Search the Terraform Registry for `avm`, or browse the AVM Terraform module index. The quickstart calls the index "the most complete way to discover published as well as planned modules." Machine-readable index data is published as `docs/static/module-indexes/TerraformResourceModules.csv` (and `…PatternModules.csv` and `…UtilityModules.csv`). Its columns include `ModuleName`, `ModuleStatus`, `RepoURL`, and `PublicRegistryReference`.
2. **Module details.** Read the registry module's Readme, Inputs, Outputs, Resources, and Examples tabs.
3. **Composition.** Copy an example (Option 1), or add a module block from "Provision Instructions" and fill in inputs (Option 2). When copying an example, replace its relative `source = "../../"` with the registry source.
4. **Version and status check.** Use the lifecycle states from `docs/content/specs-defs/module-lifecycle.md`: Proposed, Available, Orphaned ("only security and bug fixes MUST be made"), and Deprecated (for Terraform, derived from the repository's `archived` flag).

**Credentialed (outside the specialist's scope).** The "Deploy your solution" section requires `az login`, selecting a subscription, and optionally `ARM_SUBSCRIPTION_ID`. It notes that AVM modules use the AzAPI provider, "which expects an authenticated Azure context." It then runs `terraform init`, `validate`, `plan`, and `apply`, and `apply -auto-approve` is suggested. The prerequisites list an Azure subscription and the Azure CLI (`usage/includes/terraform-prerequisites.md`). Without credentials the specialist can produce configuration plus static checks, but not a real `terraform plan`.

Findings from checking the quickstart against the registry and module repositories on 2026-12-22:

| Module (registry, namespace `Azure`, provider `azurerm`) | Index status | Registry latest | Relevance |
| --- | --- | --- | --- |
| `avm-res-web-site` | Available | 0.25.1 | Function App. The repo has `examples/flex_consumption` and `examples/storage_uses_managed_identity`. |
| `avm-res-web-serverfarm` | Available | 2.1.0 | Hosting plan |
| `avm-res-storage-storageaccount` | Available | 0.11.1 (GitHub release v0.11.2 is newer) | Includes a `modules/table` submodule and `main.tables.tf` |
| `avm-res-keyvault-vault` | **Orphaned** | 0.13.2 | Security and bug fixes only |
| `avm-res-managedidentity-userassignedidentity` | Available | 0.6.0 | User-assigned identity |
| `avm-res-operationalinsights-workspace` | Available | 0.8.0 | Log Analytics |
| `avm-res-insights-component` | Available | 0.5.0 | Application Insights |
| `avm-ptn-function-app-storage-private-endpoints` (pattern) | Available | — | Function App with private-endpoint storage |

- **The quickstart's sources don't resolve as written.** The quickstart uses sources such as `Azure/avm-res-keyvault-vault/azure` and `Azure/avm-utl-regions/azure`. The registry API returned 404 for the `/azure` provider segment and 200 for `/azurerm`. Option 2 pins `version = "1.0.0"`, which is not among the 32 published versions of the Key Vault module (latest 0.13.2). A selection procedure should take sources and versions from the registry or the index CSV, never from the quickstart text.
- **Registry publishing can lag GitHub releases.** The storage account module shows v0.11.2 on GitHub and 0.11.1 on the registry. AVM's notice on the HCP Terraform incident (HCSEC-2026-64, `docs/content/news/hcp-terraform-incident-hcsec-2026-64.md`) records an outage of registry publishing, restored 15 December 2026. Registry-only pinning, as TFFR1 requires, is again the supported path.
- **Telemetry is a consumer-facing input.** AVM examples expose `enable_telemetry`, and the quickstart tells users to set it to true or false. The selection output should state the chosen value.

## Risks: skills and test modes that can create cloud resources

| Item | Can it create resources? | Source |
| --- | --- | --- |
| `terraform test`, default mode | **Yes.** "By default, each `run` block executes with `command = apply`" and "tests within Terraform create real infrastructure." | [Terraform tests docs](https://developer.hashicorp.com/terraform/language/tests) |
| `terraform-test` skill integration pattern | **Yes.** It names `*_integration_test.tftest.hcl` files as "apply mode — creates real resources" and documents `-no-cleanup`, which leaves real resources in place. | `terraform-test/SKILL.md`, "File Structure" and "Cleanup" |
| `terraform test` with `command = plan` and a real provider | No resources, but **it still needs credentials** for azurerm or azapi. The skill's CI guide labels plan mode "no credentials needed", which holds only with mocks. | `terraform-test/references/CI_CD.md`; AVM quickstart AzAPI note |
| Mock providers (`mock_provider`, `override_resource`) | No. HashiCorp says mocks test "without creating infrastructure or requiring credentials" (Terraform v1.7.0+). | [Terraform mocking docs](https://developer.hashicorp.com/terraform/language/tests/mocking) |
| `run-acceptance-tests` (HashiCorp) | **Yes.** "acceptance tests create **real infrastructure** against the provider's live API, which may incur cost." This skill is for provider development and is excluded. | `run-acceptance-tests/SKILL.md` |
| `terraform-search-import` (HashiCorp) | It reads live cloud inventory and imports resources into state. Its `scripts/list_resources.sh` runs `terraform init -upgrade`. It needs credentials and is excluded. | `terraform-search-import/SKILL.md` and its script |
| AVM quickstart deploy steps | **Yes.** `terraform apply`, with `-auto-approve` suggested | Quickstart, "Deploy your solution" |
| `azure-verified-modules` TFNFR36 | Assumes tests against real subscriptions with forced deletion | `azure-verified-modules/SKILL.md` |
| Microsoft skills | No scripts. Some linked pages are CLI or PowerShell how-tos (for example, `azure-table-storage` links PowerShell entity operations), so harm would require the agent to act on them with credentials it should not have. | Skill category indexes |

Two conflicts between sources:

- **Mocks with `apply`.** The skill's `references/MOCK_PROVIDERS.md` says "Plan mode only — mocks don't work with `command = apply`". HashiCorp's mocking docs describe mocks in "a `plan` or `apply` operation." The product docs are authoritative. Either way, credential-free tests must use mocks.
- **Plan mode and credentials.** The skill implies plan mode is always credential-free. The Terraform docs don't say so, and AzAPI "expects an authenticated Azure context." Plan mode is credential-free only when every provider is mocked or overridden.

For the specialist, a safe test policy is: every `run` block sets `command = plan`, every Azure provider is a `mock_provider`, and `-no-cleanup` is never used. That policy belongs in the Agent-Toolkit wrapper or the task handoff contract, because the upstream skill defaults to apply.

## Platform compatibility

| Platform | Microsoft skills | HashiCorp skills |
| --- | --- | --- |
| Claude Code | Native plugin (`.claude-plugin/`) or `.claude/skills/` | Native plugin (`terraform@hashicorp`) or `npx skills add` |
| Codex | Native plugin (`.codex-plugin/` and `.agents/plugins/marketplace.json`) or `.codex/skills/` | Native plugin through `.agents/plugins/marketplace.json` |
| Hermes Agent (Linux) | Not listed upstream. Hermes skills follow the agentskills.io standard, which matches the Microsoft frontmatter. Needs the Learn MCP server or a web tool, plus mapping of `read_file` and `fetch_webpage`. | Not listed upstream. Plain `SKILL.md` with no `platforms` field, so Hermes loads it on Linux. Needs a terraform binary for `fmt`, `validate`, and `test`. |

Hermes behaviors that matter for governed releases (Hermes `user-guide/features/skills.md`):

- "The agent can modify or delete any skill," including skills under `external_dirs`. Skill writes are ungated by default (`skills.write_approval: false`). Turning on the gate stages `skill_manage` writes, but "doesn't cover direct edits of skill files by the generic file tools or the terminal." To keep the Agent-Toolkit release immutable, mount it read-only rather than relying on the gate.
- Precedence is `project → local → skills.create_dir → external_dirs`. A same-named project or local skill silently shadows an Agent-Toolkit skill, with only a logged warning.
- GitHub installs through the Skills Hub record the source URL, content hash, and scan findings in `skills/.hub/lock.json`. The optional SkillEvaluator scan is advisory only.

## Gaps

1. **Consuming published AVM modules.** No upstream skill covers selection, version pinning, or lifecycle checks. Agent-Toolkit would need its own skill, built from the read-only steps above and the module index CSVs.
2. **Managed identity.** No dedicated Microsoft skill exists. Combine `azure-rbac` and `azure-functions`, or link the Learn managed identity pages from the AVM selection skill.
3. **Credential-free test policy.** Upstream `terraform-test` defaults to apply mode and makes partly inaccurate credential claims. A wrapper rule or contract clause is needed (see "Risks").
4. **Azure-specific style.** `terraform-style-guide` uses AWS examples, and its provider-version advice conflicts with AVM. Pair it with the AVM provider window, or extract the relevant AVM code-style rules (TFNFR4, TFNFR6–8, and the variable and output rules) for consumer code.
5. **Hermes qualification.** Neither vendor lists Hermes. Tool-name mapping, network egress to `learn.microsoft.com` and `registry.terraform.io`, and a pinned terraform binary must be proven on the Hermes host before activation.

## Sources

- MicrosoftDocs/Agent-Skills at `245898ab…`: `README.md`, `LICENSE`, `LICENSE-CODE`, `docs/CATALOG.md`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, and `skills/{azure-functions, azure-table-storage, azure-key-vault, azure-monitor, azure-security, azure-rbac, azure-well-architected}/SKILL.md`
- hashicorp/agent-skills at `5e30fa5c…`: `README.md`, `LICENSE`, `SKILLS.md`, `SUPPORTED_MODELS.md`, `plugins/terraform/{README.md, .claude-plugin/plugin.json, .codex-plugin/plugin.json}`, and `plugins/terraform/skills/{azure-verified-modules, terraform-style-guide (with SECURITY.md), terraform-test (with references), run-acceptance-tests, terraform-search-import (with scripts/list_resources.sh)}`
- Azure/Azure-Verified-Modules at `705bea75…`: `docs/content/usage/quickstart/terraform.md`, `docs/content/usage/includes/terraform-prerequisites.md`, `docs/content/specs-defs/module-lifecycle.md`, `docs/content/news/hcp-terraform-incident-hcsec-2026-64.md`, and `docs/static/module-indexes/Terraform{Resource,Pattern}Modules.csv`
- AVM module repositories (`Azure/terraform-azurerm-avm-res-*`): latest releases and repository trees, read 2026-12-22
- Terraform Registry API: `registry.terraform.io/v1/modules/Azure/<module>/<provider>`, read 2026-12-22
- HashiCorp docs: [Tests](https://developer.hashicorp.com/terraform/language/tests) and [Mocking](https://developer.hashicorp.com/terraform/language/tests/mocking)
- MicrosoftDocs/mcp at `866ce7dc…`: `README.md`
- NousResearch/hermes-agent at `1d5389da…`: `apps/docs/content/en/user-guide/features/skills.md`
