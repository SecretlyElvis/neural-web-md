---
title: 3-Tier Workflow for Terraform
description: A reference-based GitHub Actions architecture that centralises task sequencing of reusable deployment stages.
---

# 3-Tier Workflow for Terraform

A pipeline template is only a starting point. Once it has been copied into dozens of repositories and customised independently, applying a common change becomes a repetitive, error-prone exercise. Over time, those copies become increasingly difficult to maintain as a consistent set.

The three-tier workflow pattern addresses this by separating the developer-controlled entry point, centrally governed orchestration, and reusable execution stages. Rather than copying the pipeline implementation into each Terraform repository, the repository references a shared workflow.

This is a generalised architecture for GitHub Actions and Terraform on AWS. The design is applicable to other deployment technologies wherever common delivery standards need to coexist with project-specific requirements.

## Design objectives

- **Single source of truth:** Maintain the common workflow logic in one controlled location rather than duplicating it across repositories.
- **Local flexibility:** Allow each infrastructure repository to expose the triggers and deployment parameters appropriate to its branching and release strategy.
- **Consistent delivery:** Run common formatting, validation, security scanning and deployment stages across participating projects.
- **Modular execution:** Compose and evolve individual stages independently without duplicating orchestration logic.
- **Reduced maintenance:** Roll out shared improvements through a controlled update to the common workflow.

## The three-tier architecture

![Three-tier architecture: developer-controlled trigger references a centrally governed master workflow, which orchestrates reusable format, lint, validate, scan, plan and apply stages.](assets/Three-Tier-Concept.svg)

| Tier | Component | Responsibility |
| --- | --- | --- |
| 1 | Trigger workflow | Lives in the infrastructure repository; collects inputs and calls the shared workflow, passing parameters. |
| 2 | Master workflow (orchestrator) | Lives in a centrally managed repository; determines what runs, when it runs and under what conditions. |
| 3 | Core stage workflows | Implement discrete tasks, such as formatting, validation, scanning, planning and applying changes. |

The trigger defines *what* values will be used during the pipeline run. The master workflow defines *the sequencing and governance of the process*. The core stages define *how each task is executed* — the specific implementation.

The master and core workflows are referenced using GitHub Actions reusable workflows (`workflow_call`), not copied into each participating repository. Repository access policies, protected branches and controlled release references help govern changes to the shared implementation.

!!! note "Reference-based does not mean immutable"

    A protected shared branch or managed release reference enables central updates, but a branch or tag may change. Pinning a specific commit SHA provides reproducibility and requires consumers to update their references deliberately. The appropriate approach depends on the organisation's release and governance requirements.

## Workflow execution

![Terraform workflow overview showing the trigger, pre-run checks, summary, parallel formatting, linting and validation, security scanning, plan and conditional apply.](assets/Terraform-Workflow-Overview.png)

1. **Pre-run checks:** Resolve configuration for the selected target environment, including the selected Terraform version for the run.
2. **Workflow summary:** Record relevant execution parameters for traceability.
3. **Quality checks:** Run formatting, linting and Terraform validation in parallel; downstream stages depend on their completion.
4. **Security scanning:** Run infrastructure-as-code analysis (Snyk in this example) and report findings when scanning is enabled. Whether findings block deployment is a policy decision; simply running a scan is not equivalent to enforcing a security gate.
5. **Terraform plan:** Generate a plan, summarise the proposed creates, updates and deletes, and store the plan as a workflow artifact.
6. **Terraform apply:** If deployment was requested and the prerequisite stages succeed, retrieve and apply the saved plan. This avoids generating a different plan at the point of execution.

A plan-only run stops after producing the plan. For an apply run, approval requirements can be enforced through GitHub deployment environments or an explicit approval gate, as appropriate to the target environment.

## Integrating the pattern into an infrastructure repository

The infrastructure repository contains only the trigger and its application-specific Terraform configuration. The shared repository contains the master workflow and reusable stages.

1. Configure the shared workflow repository to allow access from authorised infrastructure repositories.
2. Add a trigger workflow under `.github/workflows/` in each infrastructure repository.
3. Configure the required inputs and credentials for the selected environments.
4. Run the trigger from the GitHub Actions tab, beginning with a plan-only execution.
5. Review the quality checks, scan findings and plan summary before enabling deployment.

### Tier 1: Example trigger workflow

The trigger below is included in the downloadable sample. It references a fictional shared repository; replace the organisation, repository and release reference with your own. The default run is a plan-only demonstration that requires neither cloud credentials nor a Snyk account.

```yaml title="terraform-trigger.yml"
name: Launch Terraform Workflow
on:
  workflow_dispatch:
    inputs:
      environment:
        description: Target environment
        type: choice
        options: [dev, test, prod]
        default: dev
        required: true
      tf_command:
        description: Terraform command
        type: choice
        options: [plan, apply]
        default: plan
        required: true
      terraform_version:
        description: Terraform version (same for plan and apply)
        type: string
        default: '1.11.4'
        required: true
      runner_type:
        description: Linux runner label
        type: string
        default: ubuntu-latest
        required: true
      aws_region:
        description: AWS region (only used with S3)
        type: string
        default: us-east-1
        required: true
      backend_mode:
        description: Local plan demo or configured S3 backend
        type: choice
        options: [local, s3]
        default: local
        required: true
      enable_snyk:
        description: Enable Snyk IaC scan (requires SNYK_TOKEN)
        type: boolean
        default: false
permissions:
  contents: read
  id-token: write
# Avoid overlapping runs against the same environment. Use backend locking as well.
concurrency:
  group: terraform-${{ inputs.environment }}
  cancel-in-progress: false
jobs:
  terraform:
    # Replace example-org with your organisation and v1 with your reviewed ref.
    uses: example-org/terraform-workflows/.github/workflows/terraform-master.yml@v1
    with:
      runner_type: ${{ inputs.runner_type }}
      terraform_version: ${{ inputs.terraform_version }}
      environment: ${{ inputs.environment }}
      aws_region: ${{ inputs.aws_region }}
      backend_mode: ${{ inputs.backend_mode }}
      tf_command: ${{ inputs.tf_command }}
      enable_snyk: ${{ inputs.enable_snyk }}
    secrets:
      CICD_ROLE: ${{ secrets.CICD_ROLE }}
      SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

The `uses` reference is the key architectural feature: the trigger delegates execution to the shared master workflow rather than embedding its implementation. `@v1` is an illustrative release reference; a reviewed commit SHA is preferable when immutable execution is required.

### Tier 2: Orchestrating the core stages

The master workflow exposes a typed `workflow_call` interface and uses the `needs` dependency graph to determine sequencing. Independent quality checks can run concurrently; a stage that depends on them can proceed only when the appropriate conditions are satisfied.

For example, assuming the reusable stages reside in the same shared repository:

```yaml title="terraform-master.yml (job graph excerpt)"
jobs:
  format-check:
    uses: ./.github/workflows/terraform-fmt-check.yml

  lint-check:
    uses: ./.github/workflows/terraform-lint.yml

  validate-check:
    uses: ./.github/workflows/terraform-validate.yml

  security-scan:
    needs: [format-check, lint-check, validate-check]
    uses: ./.github/workflows/terraform-snyk.yml
    secrets:
      SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

This intentionally abbreviated graph illustrates dependencies, not a complete executable workflow. An implementation also passes each stage's required inputs, declares its secrets, configures permissions, and includes the setup, summary, plan and conditional apply stages.

Local reusable-workflow references (`./.github/workflows/...`) resolve from the same commit as the calling master workflow. This keeps related stage implementations aligned with the selected master revision.

### Tier 3: Core stage workflows

Each stage has a narrowly defined responsibility and exposes only the inputs required to perform it. For example, a format-check stage receives the source configuration and checks formatting; it does not need deployment credentials or knowledge of the full orchestration sequence.

To introduce a new stage:

1. Define its purpose, inputs, outputs and required permissions.
2. Implement it as a reusable workflow exposing `workflow_call`.
3. Add a job referencing it from the master workflow.
4. Update `needs` dependencies and conditions for the upstream and downstream stages.
5. Validate successful, failed and skipped execution paths before releasing the shared change.

An approval gate, for instance, would sit between the successful Terraform plan and the apply stage when the deployment policy requires human review. It should not require a separate copy of the entire pipeline.

## Credentials and access boundaries

Separating orchestration from execution does not remove the need for authorisation. For a typical AWS implementation, the following are illustrative credential requirements, not a prescription for every organisation.

| Credential | Purpose |
| --- | --- |
| `CICD_ROLE` | AWS IAM role ARN used with GitHub's OIDC identity to obtain short-lived AWS credentials. The ARN identifies a role; it is not itself an AWS access key. |
| `SNYK_TOKEN` | Authorises the infrastructure-as-code security scanner, where Snyk is used. |
| `MODULE_READ_TOKEN` | Optional restricted credential for accessing private shared Terraform modules. |
| `REGISTRY_READ_TOKEN` | Optional restricted credential for pulling private build images. |

Only `CICD_ROLE` and `SNYK_TOKEN` are used by the downloadable sample, and only for the optional AWS and Snyk paths respectively. The other entries illustrate possible extensions.

Configure secrets and variables in the calling repository, authorised organisation scope or applicable deployment environment, according to their ownership and scope. The shared workflow's availability does not automatically grant access to another repository's secrets. Define the necessary `workflow_call` secret interfaces and pass only the credentials needed at each tier; nested calls must forward the required secrets at each hop, by name or through permitted inheritance. Environment secrets and approval rules are attached to the executing jobs, not assumed to propagate automatically from the caller.

Key operational considerations:

- Restrict access to shared workflows, runners, images, backends and Terraform state; validate inputs at the trust boundary rather than treating a caller's request as authorisation.
- Use least-privilege OIDC trust policies and avoid long-lived credentials where supported.
- Protect deployment environments and shared workflow release references; use reviewed updates and pin dependencies where reproducibility is important.
- Store Terraform plan artifacts securely, with appropriate access controls and retention, as they may contain sensitive values.
- Define explicit security-scan failure thresholds and verify that failed checks cannot be bypassed by an unintended dependency or conditional expression.

## Operational trade-offs

The benefit of centralisation is also its principal risk: a change to shared workflow logic may affect many repositories. A controlled release process, compatibility testing, a clear input contract and a rollback strategy are therefore essential. The trigger remains small, but its interface needs to be maintained as carefully as any other shared API.

This pattern is most valuable where multiple infrastructure repositories require consistent governance and execution while retaining autonomy over when and how they initiate deployments. It avoids the ongoing maintenance burden of independently customised templates without requiring every project to adopt the same branching strategy.

## Download the reference implementation

[Download the three-tier Terraform workflow sample (ZIP)](assets/terraform-master-workflow-sample.zip){ .md-button .md-button--primary }

The archive contains two example repository structures ready to configure: a shared master workflow with reusable core stages, and an infrastructure repository with a trigger, a minimal Terraform configuration and environment inputs. Start with the instructions in `README.md` to run a plan-only demonstration without an AWS or Snyk account. Optional Snyk scanning and an AWS S3-backed deployment are documented separately. No credentials or pre-existing infrastructure are included.

!!! warning "Reference proof of concept only"

    Provided as-is, without guarantees of suitability, security or fitness for any particular purpose. The example must be reviewed, configured and tested before use in a real environment. In particular, configure deployment approvals, cloud access and state isolation before enabling apply.

## Further reading

- [GitHub Actions: Reusing workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows)
- [GitHub Actions: Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax)
- [GitHub Actions: Reusing workflow configurations](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations)
