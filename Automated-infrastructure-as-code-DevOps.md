## Reasoning
Using the console and CLI is like using a credit card. It is easy to rack up lots of debt with no clue how it came about. Stack drifts, unversioned changes, and misconfigured infrastructure are just some of the long-term pains that it causes.

## Changes needed
### HashiCorp Cloud Platform Terraform
I will use [HCP Terraform](https://developer.hashicorp.com/terraform/cloud-docs). It is free for me as a solo user, stores state securely, and helps me automate stack management. I'm doing this to flatten the learning curve, but storing state files in S3 is always on the cards.

### Integration with GitHub Actions, Deployments API
I will choose an [API-driven workflow](https://developer.hashicorp.com/terraform/tutorials/automation/github-actions) over HCP Terraform's ready-made [VCS-driven workflow](https://developer.hashicorp.com/terraform/tutorials/cloud-get-started/cloud-create-vcs-workspace) as it offers more customisability and observability (workflow config is fully specified and versioned through GitHub Actions).

A HCP workspace can only hold one state file, so one workspace is needed per environment.

I considered having an ephemeral dedicated staging environment for each PR to allow changes to tested independently. It would be created on a manual trigger and destroyed once the PR is merged or closed, or auto-destroyed after prolonged inactivity (to guard against failed teardowns).

- Pushes to the branch will generate a plan in HCP Terraform
- Manual triggering allows me to review the Terraform plan carefully and avoid unnecessary infrastructure changes when the code is not ready.
- Other PR checks should also be triggered manually to avoid wasted CI/CD runs on code that is not ready (add Terraform linting and formatting). All code linting and formatting workflows should be gated on paths.
- Existing Vercel and Railway deployment status reporting will be replaced by calls to GitHub's Deployments API

```mermaid
flowchart TD
    subgraph "Feature branch"
        staging_code_initial["Code for new feature (undeployed)"]
        staging_infra_initial["Deployed to dedicated staging"]
        staging_final["All checks pass on final commit deployed to staging"]
        staging_destroy["Staging infra destroyed"]
    end

    subgraph "Production"
        prod_initial["Initial production code + infra"]
        prod_final["Final production code + infra"]
    end

    prod_initial --"PR opened"--> staging_code_initial
                 --"Manually apply generated Terraform plan to staging"--> staging_infra_initial
                 --"Manually apply generated Terraform plan to staging"--> staging_final
                 --"PR merged, Terraform plan + apply to main"--> prod_final
    staging_final -."Automatic teardown".-> staging_destroy
```

After reading up on [how DevOps teams do environments](https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/introduction.html), I refreshed my mental model of what I'm actually doing now.

long-lived staging environment + prod, with per-PR isolation only at the app layer (a container/task per PR inside the shared VPC). You keep the "test changes independently" property for 95% of PRs — which are app changes — and pay for the network layer once. Reserve full-stack ephemeral for the rare PR that actually changes infrastructure/.

Gate the Terraform workflow on paths: ['infrastructure/**']
Doing tagging of staging 
All under a single AWS account

Only 1 staging, 1 prod, no development environment (local), decouple code and deployment

Spin up dev tied to PR if needed, time to live, tied to PR lifecycle

### Pre-commit hooks
Run linter and formatter pre-emptively on backend, frontend, and Terraform files to avoid wasted CI/CD runs due to trivial failures that require pipeline re-runs

### Compose Dependabot PRs
Dependabot PRs run with a [read-only token](https://github.blog/changelog/2021-10-06-github-actions-workflows-triggered-by-dependabot-prs-will-respect-permissions-key-in-workflows/) and no access to secrets by default, so they can't reach AWS even if triggered. Sthere is no risk of bill shocks.

### PR previews as staging
To make up for a lack of a stable staging environment, I can deploy pull requests to a preview environment. Vercel/Render automatically deploy pull requests to a unique preview URL. While this is a paid feature with Railway, I'm able to achieve the same by using GitHub Actions to trigger deployments via the CLI.

### CORSMiddleware regex for Vercel preview URLs
Dropping `dev` means Vercel preview URLs are the only staging environment.
These URLs are unique per pull request (e.g. `https://canary-abc123.vercel.app`), so they cannot be enumerated in the `ALLOWED_ORIGINS` list. 
Instead, `CORSMiddleware` is configured with `allow_origin_regex` to match the predictable Vercel subdomain pattern:

```
https://canary-.*-sy8lows-projects\.vercel\.app
```

The `ALLOWED_ORIGINS` variable continues to hold the explicit whitelist for `localhost:5030` (dev) and the stable production URL.

### CI pipeline
A GitHub Actions workflow must run on every pull request and report 3 status checks necessary for merging to `main`:
- **Frontend:** TypeScript compiler check and ESLint
- **Backend:** Ruff lint and format check
- **Backend-deploy:** Preview deployment of backend

### Healthy deployment
Vercel integrates with GitHub Actions, so a successful frontend preview deployment becomes a reportable status check that can be required before merge.

### Code scanning
GitHub CodeQL and Dependabot are enabled on the repository to surface security vulnerabilities in code and dependencies respectively.