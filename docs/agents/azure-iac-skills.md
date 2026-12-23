# Azure specialist skills

Which skills the `azure-iac` **specialist profile** uses, how it selects Azure Verified Modules (AVM), and how it validates without an Azure login. The reasons are in [ADR 0017](../adr/0017-avm-first-azure-specialist-with-two-own-skills.md). Neither skill has been released yet.

## Skills and sources

| Skill | Role |
| --- | --- |
| `terraform-azure` (revised) | Applies the owner's naming, tagging, region, security, and style rules |
| New AVM skill (not yet named) | Selects AVM modules, writes the assessment, and runs offline validation |

- **Delivery:** one Agent-Toolkit **operational skill release** holds both skills and the governance and style guides that `terraform-azure` refers to. The specialist's OS user can read it but not change it.
- **Updates:** only between tasks. Each task records the release version.
- **Approved sources:** Microsoft Learn through its MCP server, the Terraform Registry, and AVM's module index and documentation. None needs a login.

## Module suitability assessment

Look for an AVM module first. Take its source and version from the registry and AVM's index at the time of the task, never from memory or the AVM quickstart. Then run five checks against one exact version, citing evidence for each:

| Check | Passes when |
| --- | --- |
| 1. Published and supported | That version is on the Terraform Registry, and AVM's index lists the module as Available |
| 2. Meets the requirements | Every requirement in the **task handoff contract** maps to a named input or output of that version, or is listed as a gap |
| 3. Meets the owner's governance | The security, naming, and tagging rules can be met, and any default that breaks one is overridden |
| 4. Fits the rest | Its Terraform and provider version limits work with the other modules in the configuration |
| 5. Works offline | A configuration using it passes `validate` and a mocked, plan-only test |

Also note the telemetry setting, extra resources created by default, and whether the version is below 1.0. These do not decide the result.

| Result | When | What the specialist does |
| --- | --- | --- |
| Suitable | All five checks pass | Uses the module |
| Suitable with exceptions | Only optional requirements are missing, or the module is Orphaned | Uses the module and lists each exception |
| Unsuitable | A must-have requirement or security rule cannot be met, versions conflict, the offline test fails, or the module is Proposed, Deprecated, or unpublished | Writes the resource directly with AzureRM, or AzAPI if AzureRM lacks the feature, and explains why |

- Never fork or copy a module to make it fit, and never use a module from outside AVM.
- Do not stop partway to ask about an exception. The human owner accepts or rejects it when reviewing the patch.
- If a direct resource cannot meet a must-have requirement either, stop and report that.

## Offline validation

Only these commands are allowed:

| Command | Condition |
| --- | --- |
| `terraform fmt` | None |
| `terraform init -backend=false` | Downloads modules and providers from the public registry |
| `terraform validate` | None |
| `terraform test` | Every `run` block sets `command = plan`, every Azure provider is mocked, and `-no-cleanup` is never used |
| `terraform version`, `terraform providers` | None |

- **Not allowed in the configuration:** `external` data sources, which run local programs even in a plan-only test, and providers from publishers other than HashiCorp and Azure.
- **Script:** the AVM skill includes a script that checks these conditions first, then runs the commands in order. Its output is the validation part of the **source evidence**.
- **What a pass means:** the configuration is consistent and plans against mocks. It does not show that a deployment will work.

## What comes back

The specialist's patch includes:

- The Terraform code, with each module pinned to the exact version assessed.
- Provider version ranges that fit AVM's limits, and the committed lock file.
- One Markdown assessment file beside the code, with a section per module: version, result, evidence for each check, exceptions, and any direct resource used instead, with the reason.

Changing a module's version means assessing it again.

## Practice assessment

**Platform qualification** for the release, done on the Hermes VM with made-up requirements before the first real task. It must show that:

1. Both skills load from the read-only copy, and an attempt to edit them fails.
2. The specialist can reach every **approved source** above.
3. It assesses the AVM storage account and Key Vault modules, and lists Orphaned as an exception for Key Vault while AVM's index still shows that status.
4. Given a requirement that no input supports, it reports the gap instead of inventing an input.
5. The script rejects a test file that uses `apply` and one with an unmocked Azure provider, then passes a correct one.

Repeat it whenever the release, Hermes, or the Terraform version changes. It does not replace the isolation test in [ADR 0015](../adr/0015-separate-os-user-for-the-azure-specialist.md), which runs before every task.
