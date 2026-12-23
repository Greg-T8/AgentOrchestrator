# AVM-first Azure specialist with two skills of our own

The `azure-iac` **specialist profile** gets two **shared skills**, both the human owner's: a revised `terraform-azure`, and a new Agent-Toolkit skill for selecting Azure Verified Modules (AVM) and testing offline. It uses an AVM module before writing a resource directly, but only after a **module suitability assessment** of one exact version. It validates only with commands that need no Azure login. No upstream skill covers consuming published AVM modules, and only the owner's skill knows the owner's naming, tagging, and region rules.

The checks, outcomes, allowed commands, and qualification steps are in [azure-iac-skills.md](../agents/azure-iac-skills.md).

## Considered Options

- **HashiCorp's `terraform-style-guide` and `terraform-test`**: rejected because the style guide's advice to use the latest major provider version conflicts with AVM's version limits, and the test skill treats creating real resources as normal. The useful part, how to write mocks, goes in the new skill.
- **Microsoft's Azure service skills**: left out for now. They are mostly links to Microsoft Learn, which the specialist can search directly. Add one only if a task shows that searching missed something it would have found.
- **Treating Orphaned modules as unsuitable**: rejected because Orphaned modules still get security and bug fixes, and the alternative is maintaining that code ourselves. Leaving a module later also means moving resources in Terraform state.
- **Forking a module to make it fit**: rejected because it loses upstream fixes and adds a module to maintain.
- **Version ranges for modules**: rejected because module inputs change between versions, so an assessment holds only for the version it looked at.

## Consequences

- `terraform-azure` has to change before release: it prefers AzureRM where AVM modules now mostly use AzAPI, and it includes `plan` and `apply` steps the specialist must not run.
- `terraform plan` needs an Azure login for AVM modules, so the specialist cannot run one. A passing result does not show that a deployment will work. Region availability, quotas, permissions, and Azure's own validation are untested until the human owner runs a real plan.
- Module fixes do not arrive automatically. Each update is a new assessment.
- The script that checks commands and tests guards against mistakes. The boundary is still the OS user without an Azure login ([ADR 0015](0015-separate-os-user-for-the-azure-specialist.md)).
