This article is about DevOps/platform engineering. - [Defending against common vulnerabilities](https://github.com/szeyoong-low/canary/wiki/Defending-against-common-vulnerabilities) covers SecOps.

## Context
The current DevOps workflow relies heavily on [abstractions provided by PaaS providers](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform). After deciding to [migrate to AWS](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform), I had to take on DevOps myself. Instead of a quick and dirty migration, I want to take this as an opportunity to shore up the robustness and automation my DevOps workflow. Moving forward, the benchmark is not what those PaaS guys can do - rather, it is my project's needs.

## Reasoning
I read up on [how DevOps teams do environments](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/introduction.html) and realised that I need to decouple code and deployment in my mental model. Under the naive workflow I'd been using, the two are one and the same.

- There was always a one-to-one correspondence between code and the infrastructure it runs on. The frontend is built and served by Vercel while the backend runs on Railway's servers. This infrastructure never changed. As I bring on new services, I need to test changes to the infrastructure layer on top of the application layer.

- I always worked on one branch at a time. Localhost was my sandbox/development/testing environment and commits pushed to PRs are immediately deployed to Vercel and Railway preview environments. With Vercel, the development environment is staging (it is per-PR). With Railway (the way I did it), staging is shared across all PRs. If I want to work on multiple branches at once, staging will become a dumping ground where changes cannot be isolated (not to mention the whiplash from infrastructure changes). 

In industry, code (and IaC) should be thought of as a specification you write and test against real infrastructure. Nonetheless, I don't want to spin up a large number of environments as it will force me to spend more time on DevOps than improving the product, not to mention multiply development and operating costs.

## Consequences/Changes needed
### HashiCorp Cloud Platform Terraform
I will use [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs). It is free for me as a solo user, stores state securely, and helps me automate stack management. I'm doing this to flatten the learning curve, but storing state files in S3 is always on the cards.

I will use an [API-driven workflow](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions) over HCP Terraform's off-the-shelf [VCS-driven workflow](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-create-vcs-workspace) as it offers more customisability and observability (workflows are fully specified and versioned through GitHub Actions).

In any case, I will set the default execution mode to remote so that all plans and applies run on HCP Terraform's infrastructure.

### Ephemeral development environments without permanent staging
Instead of having a permanent staging environment, I will only use dedicated ephemeral development environments for each PR that also double as a staging environment (a smoke test before entering production). This allows multiple branches to be tested independently and concurrently.

```mermaid
---
Infrastructure - Deployments to environments (not code)
---

flowchart LR
    Production
    Development
    Local

    Production -- "New branch + PR opened" --> Local
               -- "Push to branch applies" --> Development
    Development -- "PR merge applies" --> Production
```

Keeping a duplicate of the production environment is potentially very costly, especially if I decide to use more expensive or server-based resources like a database. It also requires more overhead to set up the DevOps pipeline and maintain it. Nevertheless, this is open for review later once a working DevOps workflow is running.

The trade-off is the risk that changes to applications break when run against production-like configurations, data volumes, and integrations. For a solo project that has yet to be fully launched to the public, an instant rollback should be sufficient to manage such incidents.

Since each feature branch is [limited to a small, self-contained change](https://github.com/szeyoong-low/canary/wiki/Trunk-based-development) (barring greenfield features, of which there is only one more left) and these ephemeral environments always start off structurally identical to the production environment, a successful deployment in development means that a successful deployment in production is highly likely.

A more serious risk is that changes to infrastructure causes production to break. This is not very likely to occur given the modest scale of my project in terms of infrastructure complexity and data volumes. An ephemeral environment exercises the create path, while production exercises the update path. Terraform plans differ enormously between the two: a resource that applies cleanly from scratch can force a replacement, hit an in-place-update restriction, or trip a dependency ordering problem when mutating existing state. If such a risk becomes unacceptable, I will create a staging environment.

Development environments should:
- Be spun up when commits are pushed to a PR branch

- Report their status through GitHub's Deployments API.

- Be spun down at the end of the PR lifecycle or after prolonged inactivity (to guard against failed teardowns).

- Structurally identical to production (with the caveat below) when created.

### Test against containerised stateful resources
Stateful resources involving high setup overhead and/or costs (e.g. RDS databases) will be containerised and/or seeded. While I lose service-specific features and fidelity, it gives me isolation at the data layer that cannot be achieved by using resources shared across all development environments. This solves the problem of local development as well without needing to use remote resources or emulators like [LocalStack](https://www.localstack.cloud/localstack-for-aws).

For now, I am using an [RDS database in development](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database) as well.

### Build once and promote
Artifacts (e.g. static bundles, container images) do not vary across environments, so ideally only tested ones reach production. Currently, Vercel and Railway deploy fresh builds to production. I will move towards immutable, environment-independent artifacts stored in a central repository and promoted through the CI/CD workflow.

### Global environment for non-zonal services
To enable this promotion workflow, I will store build artifacts like frontend bundles and backend container images in a global environment.

- This environment will also hold [AWS global and regional services](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/regional-services.html) (cannot be held in a VPC)

- This environment will be managed through Terraform but runs will be triggered using the CLI as they are rare and are a shared-fate concern. For a solo project, a manual trigger is the most intentional way to do it. Triggering it as part of a CI/CD workflow can lead to inadvertent changes.

- Object stores and databases holding user data will be tied to specific environments, not global. This is so that there is a firewall between development and production data.

- Since build artifacts are held globally, it does not matter which of the workflows to destroy development infrastructure or deploy to production run first. There is no workflow race hazard.

### Single AWS account
All environments will be housed under a single AWS account for simplicity of management and monitoring. Resources will be distinguished with environment tags and access will be managed with [Attribute-based access control](https://github.com/szeyoong-low/canary/wiki/Defending-against-common-vulnerabilities). I will also append a per-environment suffix (e.g. `development-pr-100`, `production`) in case AWS requires names that are unique globally/regionally/per-account.

Admittedly, [account-per-environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) is standard industry practice as it limits the blast radius of mistakes. However, it requires more overhead such as setting up an organisation. I will consider splitting production out once I have everything up and running, and it will be much easier.

### Resource naming conventions
Since AWS uses PascalCase, I will use kebab-case to distinguish defaults from custom resources.

### Tagging
- All resources will be tagged with their `function`: access-control, billing, compute, storage, logging, infrastructure-as-code.

- Resources tied to deployments will be tagged with their `environment`: development (PR tagged separately), production, global, account

- Tagging should be managed by the provider's default tags whenever applicable. For a start, I will add `managed_via = "terraform"` so drifts are easily identifiable. (Console-managed resources are tagged with `console`)

This gives me full visibility of all resources using the Resource Groups & Tag Editor and enables [Attribute-based access control](https://github.com/szeyoong-low/canary/wiki/Automated-Infrastructure-as-Code-provisioning).

### Organising Terraform modules and workspaces
- A HCP workspace can only hold one state file, so one workspace is needed per environment. All of them will be grouped under the same project. Workspaces are named after their environments and PRs associated (e.g. `development-pr-n` for development), and workspace names are to be passed as the `TF_WORKSPACE` environment variable.

- Ephemeral development workspaces are created using the `tfe` Terraform provider so that I can manage them as Terraform code instead of through raw API calls.

- The infrastructure is defined in a root module that is parameterised per environment. These variables are:

| Dimension | Example | Source |
|---|---|---|
| Identity | Environment name (determines resource name suffix and tag) | `terraform.workspace` |
| Environment type configs | Instance sizes, data lifecycle policies | Declared in `.tfvars` (one for production, one for development - structurally identical) |
| Wiring | ARNs of shared resources | Data sources/remote state from bootstrap workspace |

- Previously, I planned to have a common workspace (`development-shared`) to own permanent resources shared across development environments, such as the [development VPC](https://github.com/szeyoong-low/canary/wiki/Setting-up-a-virtual-private-cloud). However, using containers to emulate expensive resources, separating storage of build artifacts, and keeping development roles in the bootstrap workspace mean that there is no apparent use case for it.

### Bootstrapping
| Layer | Workspace | Manages | Authentication |
|---|---|---|---|
| 0 | bootstrap | AWS OIDC IAM roles (to avoid circular dependency) | Its own OIDC role, created through clickops and self-managed (but read-only) |
| 1 | workspace-manager | All HCP workspaces | TFE_TOKEN (no AWS at all) |
| 2 | production, development-pr-n | Actual infrastructure | Roles from layer 0 |

When a new type of resource is brought online, layer 0 must be run to adjust the policies attached to the associated OIDC role before layer 2 runs.

The bootstrap and workspace-manager workspaces were created through the console to circumvent the chicken-and-egg problem. workspace-manager itself is managed through the console. The most sensible way to run boostrap is through the Terraform CLI (runs still happen remotely) as it concerns the fundamental capabilities of Terraform in my DevOps workflow. workspace-manager is run as part of the PR lifecycle.

Each layer is placed in a separate root module so that we don't upload every one for plan and apply runs even though all but one will be dead weight. We also avoid having large numbers of resources conditional on environment. (Note that a Terraform config can't create the workspace it runs in.)

### Integration with GitHub Actions
#### Production
Every pushed commit will generate a plan against main in HCP Terraform that is commented in the PR. These will be applied automatically upon PR merge. Merging is tantamount to signing off the plan!

> TODO: Failed to delete comment!

I considered applying the plan manually, but this introduces room for human error. For example, let's say PR B is merged after PR A. The branch protection policy guarding PRs targeting a stale version of main enforces that B plans against the state after A (B must pull A's changes to the Terraform config). What happens if B's plan is applied first? Since Terraform plans are diffs, A's changes will be applied twice! Worse still, what if an approver forgets to apply a plan?

To prevent race hazards, I added a concurrency group to queue infrastructure plans and applications sequentially.

#### Development
To grant development workspaces access to AWS via OIDC, I created the necessary OIDC provider and IAM role in the bootstrap workspace. The relevant environment variables (wildcarded) are held in a variable set, which every development workspace is seeded with.

The development deployment workflow passes the list of currently open PRs as a variable. The Terraform provider then does a declarative reconciliation. This creates and destroys workspaces if necessary, so workspace lifecycle management is automated. The `tfc-workflows-github` actions have no input for setting Terraform variables. Rather than a separate API call, Claude suggested writing a pull-requests.auto.tfvars file into terraform/workspace-manager/ just before upload. Terraform auto-loads any `*.auto.tfvars` in the config directory, and the upload step packages the whole directory. This allows the value to travel with the config version.

Closing a PR whose infrastructure wasn't destroyed first makes this apply fail rather than orphan AWS resources. The infrastructure lifecycle must run first to destroy resources tied to closed PRs. Permanent workspaces can never be destroyed through Terraform. The PR lifecycle is wrapped around the workspace workflow, which is in turn wrapped around the infrastructure lifecycle.

The bootstrap workspace is managed through this so that its settings can be specified as code and it can be accorded deletion protection. However, its OIDC credentials should be managed through the console so that layer 0's functioning does not depend on layer 1 on top of it.

> TODO: Inactivity auto-deletion

```mermaid
flowchart LR
    GitHub["GitHub Actions"]
    HCP["HCP Terraform"]

    GitHub -- "Team token" --> HCP
           -- "Plan & apply" --> State
           --> HCP
           -- "OIDC" --> AWS
```

Additional quality-of-life improvements:
- Branches should be deleted when PRs are closed

> TODO: Skip building resources that are unchanged with `actions/cache`

#### Status reporting
> TODO

### Protection against stack drifts
> TODO: Schedule Terraform plans against production that fire alerts if the plan is non-empty.

### Static code analysis
- **Frontend:** TypeScript compiler, ESLint, Prettier
- **Backend:** Ruff format and lint
- **Infrastructure:** Terraform format and validate, TFLint
- **Actions:** YAML formatting and linting

- Check and fix these pre-emptively on the local machine as pre-commit and pre-push hooks to avoid wasteful remote CI/CD re-runs due to trivial failures.

> TODO: These status checks should pass automatically if there are no changes since the last run (git diff check) or versus the base branch (path filter).

> TODO: Orchestrator that makes workflows depend on one another