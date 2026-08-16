## Context
The current DevOps workflow relies heavily on [abstractions provided by PaaS providers](https://github.com/szeyoong-low/canary/wiki/Deploy-full-stack-on-AWS-with-Terraform). After deciding to [migrate to AWS](https://github.com/szeyoong-low/canary/wiki/Deploy-full-stack-on-AWS-with-Terraform), I had to take on DevOps myself. Instead of a quick and dirty migration, I want to take this as an opportunity to shore up the robustness and automation my DevOps workflow. Moving forward, the benchmark is not what those PaaS guys can do - rather, it is my project's needs.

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
    Local -- "Changes to infrastructure detected/feature is ready" --> Development
    Development -- "PR merged, Terraform plan + apply to main" --> Production
```

Keeping a duplicate of the production environment is potentially very costly, especially if I decide to use more expensive or server-based resources like a database. It also requires more overhead to set up the DevOps pipeline and maintain it. Nevertheless, this is open for review later once a working DevOps workflow is running.

The trade-off is the risk that changes to applications break when run against production-like configurations, data volumes, and integrations. For a solo project that has yet to be fully launched to the public, an instant rollback should be sufficient to manage such incidents.

Since each feature branch is [limited to a small, self-contained change](https://github.com/szeyoong-low/canary/wiki/Trunk-based-development) (barring greenfield features, of which there is only one more left) and these ephemeral environments always start off structurally identical to the production environment, a successful deployment in development means that a successful deployment in production is highly likely.

A more serious risk is that changes to infrastructure causes production to break. This is not very likely to occur given the modest scale of my project in terms of infrastructure complexity and data volumes. If such a risk becomes unacceptable, I will create a staging environment.

Development environments should be:
- Spun up only when needed
    - All PRs need to be successfully deployed to the development environment on their final commit (done by calling GitHub's Deployments API).

    - For PRs that involve changes at the infrastructure layer, the remote development environment will be spun up early and automatically (via the Terraform API) to serve as a dedicated ephemeral development environment.

    - For PRs that only involve changes at the application layer, development will be done locally until the remote development environment is triggered manually to satisfy CI/CD.

- Destroyed at the end of the PR lifecycle or auto-destroyed after prolonged inactivity (to guard against failed teardowns).

- Structurally identical to production (but scaled down) when created.

> TODO: How to give development environments a consistent DNS name

### Shared development resources
Stateful resources involving high setup overhead and/or costs (e.g. RDS databases, S3 buckets holding generated chart configs) will be permanent and shared across all development environments (tagged with `development-shared`). However, database schema changes are now a shared-fate concern across concurrent PRs. Given that this is a small-scale solo project, concurrent schema changes are unlikely and a lesser concern than the high cost of RDS databases (~ $12/month).

If local environments need resources that cannot be emulated locally, they will use these shared development resources. Claude suggested [LocalStack](https://www.localstack.cloud/localstack-for-aws), but I don't want to manage the complexity of setting up local emulation for now.

### Tagging
- All resources will be tagged with their `function`: billing, compute, storage, observability, etc.

- Resources tied to deployments will be tagged with their `environment`: development (with PR too), production

- Tagging should be managed by the provider's default tags whenever applicable. For a start, I will add `managed_by = "terraform"` so drifts are easily identifiable.

### Build once and promote
Artefacts (e.g. compiled TS, container images) do not vary across environments, and it is important that only tested ones reach production. For the frontend, stop using `VITE_*` environment variables as they are inlined at build time. Inject them at runtime.

This means that the container registry needs to be shared by all environments so that artefacts are preserved.

### Single AWS account
All environments will be housed under a single AWS account for simplicity of management and monitoring. Resources will be distinguished with environment tags and access will be managed with [Attribute-based access control](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html). I will also append a per-environment suffix (e.g. `dev-pr-100`, `prod`) in case AWS requires names that are unique globally/regionally/per-account.

Admittedly, [account-per-environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) is standard industry practice as it limits the blast radius of mistakes. However, it requires more overhead such as setting up an organisation. I will consider splitting production out once I have everything up and running, and it will be much easier.

### Organising Terraform modules and workspaces
- A HCP workspace can only hold one state file, so one workspace is needed per environment. All of them will be grouped under the same project. Workspaces are named after their environments (`development-pr-n` for dev).

- A common workspace will own permanent resources shared across environments, including the [development VPC](https://github.com/szeyoong-low/canary/wiki/Separate-Prod-and-Dev-VPCs), shared development resources, and ECR.

- The infrastructure is defined in a root module that is parameterised per environment. These variables are:

| Dimension | Example | Source |
|---|---|---|
| Identity | Environment name (determines resource name suffix and tag) | `terraform.workspace` |
| Environment type configs | Instance sizes, data lifecycle policies | Declared in `.tfvars` (one for prod, one for dev - structurally identical) |
| Wiring | ARNs of shared resources | Data sources/remote state from bootstrap workspace |

- `TF_WORKSPACE` must be set

### Integration with GitHub Actions
- Infrastructure changes will generate a plan in HCP Terraform that is commented in the PR. These must be applied manually so that I can review them carefully as infrastructure destruction is often irreversible. Plan applications to main are gated by an environment with a protection rule.

- Branches should be deleted when PRs are closed

- Skip building resources that are unchanged with `actions/cache`

### Protection against stack drifts
Schedule Terraform plans against production that fire alerts if the plan is non-empty.

### Static code analysis
- **Frontend:** TypeScript compiler, ESLint, Prettier
- **Backend:** Ruff format and lint
- **Infrastructure:** Terraform format and validate, TFLint

- Check these pre-emptively on the local machine as pre-commit hooks to avoid wasteful remote CI/CD re-runs due to trivial failures.

- Remote CI/CD runs should be triggered manually to avoid runs on code that is not ready yet.

- These status checks should pass automatically if there are no changes since the last run (git diff check) or versus the base branch (path filter).