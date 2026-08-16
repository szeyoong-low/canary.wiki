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

### Environments
- One for production

- One for staging (permanent), to always start off structurally identical to production (but scaled down) and to be used by one branch at a time
    - Create a GitHub Actions concurrency group on the staging deployment job to serializes runs
    - Create a GitHub Environment with myself as the required reviewer
    - HCP Terraform also locks the workspace during runs to prevent concurrent infrastructure changes

- For PRs that involve changes at the infrastructure layer, a dedicated ephemeral development environment will be spun up automatically (via the Terraform API) and destroyed once the PR is merged or closed, or auto-destroyed after prolonged inactivity (to guard against failed teardowns).

- For PRs that only involve changes at the application layer, development will be done locally. Resources that cannot be recreated locally (e.g. S3 buckets) will use sandboxed resources tagged with `development-shared`. Claude suggested [LocalStack](https://www.localstack.cloud/localstack-for-aws), but I don't want to manage the complexity of setting up local emulation for now.

- All environments will be housed under a single AWS account for simplicity of management and billing. Resources will be distinguished with environment tags and access will be managed with [Attribute-based access control](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction_attribute-based-access-control.html).

- A HCP workspace can only hold one state file, so one workspace is needed per environment.

- The infrastructure is defined in a root module that is parameterised per environment.

### Integration with GitHub Actions
- All PRs need to be manually deployed to staging and receive successful status checks on their final commit.

- Whenever there is a remote environment in play, infrastructure changes will generate a plan in HCP Terraform. These must be applied manually so that I can review them carefully. Applications to main are gated by an Environment with a protection rule.

- Deployment status reporting is done by calling GitHub's Deployments API

- Skip building resources that are unchanged with actions/cache

- Branches should be deleted when PRs are closed

```mermaid
---
Infrastructure - Deployments to environments (not code)
---

flowchart LR
    Production
    Staging
    Development
    Local

    Production -- "New branch + PR opened" --> Local
    Local -- "Changes to infrastructure detected" --> Development
    Development -- "Feature is ready" --> Staging
    Local -- "Feature is ready" --> Staging
    Staging -- "PR merged, Terraform plan + apply to main" --> Production
```

### Protection against drifts
Scheduled Terraform plans against production that fires alerts if the plan is non-empty.

### Static code analysis, pre-commit hooks
- **Frontend:** TypeScript compiler, ESLint, Prettier
- **Backend:** Ruff format and lint
- **Infrastructure:** Terraform format and validate, TFLint

- Check these pre-emptively on the local machine as pre-commit hooks to avoid wasteful CI/CD re-runs due to trivial failures (CI/CD runs are triggered automatically on every push).

- These status checks should pass automatically if there are no changes since the last run (git diff check) or versus the base branch (path filter).