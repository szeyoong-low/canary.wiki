## Context
The current DevOps workflow relies heavily on [abstractions provided by PaaS providers](https://github.com/szeyoong-low/canary/wiki/Deploy-full-stack-on-AWS-with-Terraform). After deciding to [migrate to AWS](https://github.com/szeyoong-low/canary/wiki/Deploy-full-stack-on-AWS-with-Terraform), I had to take on DevOps myself. Instead of a quick and dirty migration, I want to take this as an opportunity to shore up the robustness and automation my DevOps workflow.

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
- One for staging, to start off with the same infrastructure production and to be used by one branch at a time
- For PRs that involve changes at the infrastructure layer, a dedicated ephemeral development environment will be spun up automatically and destroyed once the PR is merged or closed, or auto-destroyed after prolonged inactivity (to guard against failed teardowns).
- For PRs that only involve changes at the application layer, development will be done locally. Resources that cannot be recreated locally (e.g. S3 buckets) will be borrowed from staging.

All of them will be housed under a single AWS account for simplicity of management and billing, but tagged with their environment.

A HCP workspace can only hold one state file, so one workspace is needed per environment.

### Integration with GitHub Actions
- All PRs need to be manually deployed to staging and receive successful status checks on their final commit.
- Whenever there is a remote environment in play, changes to infrastructure will generate a plan in HCP Terraform. These must be applied manually so that I can review the Terraform plan carefully.
- Existing Vercel and Railway deployment status reporting will be replaced by calls to GitHub's Deployments API

```mermaid
---
Infrastructure - Deployments to environments (not code)
---

sequenceDiagram
    participant Production
    participant Staging
    participant Development
    participant Local

    Production->>Local: New PR opened
    Local->>Development: Changes to infrastructure detected
    Development->>Staging: Feature is ready
    Local->>Staging: Feature is ready
    Staging->>Production: PR merged, Terraform plan + apply to main
```

### Static code analysis, pre-commit hooks
- **Frontend:** TypeScript compiler check and ESLint
- **Backend:** Ruff lint and format check
- **Infrastructure:** Terraform format and validate

- All these should be run pre-emptively on the local machine as pre-commit hooks to avoid wasteful CI/CD re-runs due to trivial failures.

- They should be triggered automatically only after the branch is deployed to staging to avoid wasted CI/CD runs on code that is not ready

- These status checks should be gated by their respective paths so that they are not triggered even when there are no changes since the last run/branching from main.

- Branches should be deleted when PRs are closed

### Compose Dependabot PRs
Dependabot PRs never change infrastructure. Moreover, they run with a [read-only token](https://github.blog/changelog/2021-10-06-github-actions-workflows-triggered-by-dependabot-prs-will-respect-permissions-key-in-workflows/) and no access to secrets by default, so they can't reach AWS even if triggered.

While there is no risk of bill shocks, it is very fond of shocking me with a massive stack of PRs that I need to update and merge one-by-one.