## Decision
Use [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow).
This means having short-lived feature branches merged into `main` via pull requests, with no permanent `dev` branch.

## Context
This is a solo project. I want to:
- Maintain a clean, linear git history
- Protect production with mandatory CI and deployment gates
- Minimise unnecessary process overhead

## Reasoning
### GitHub Flow over GitFlow
GitFlow uses a permanent `dev` branch as a staging ground: features merge into `dev`, then `dev` merges into `main` for a release.
This means two pull requests per feature, which is helpful for teams coordinating parallel work.

GitHub Flow removes the intermediate branch. A feature branch is cut from `main`, developed, and merged back via a single pull request once CI passes and the deployment is healthy.

### PR previews as staging
To make up for a lack of a stable staging environment, I can deploy pull requests to a preview environment. Vercel/Render automatically deploy pull requests to a unique preview URL. While this is a paid feature with Railway, I'm able to achieve the same by using GitHub Actions to trigger deployments via the CLI.

## Consequences

### Branch protections on `main`
- Require a pull request before merging (no direct pushes)
- Require status checks to pass (CI + deployment)
- Require linear history

### CORSMiddleware regex for Vercel preview URLs
Dropping `dev` means Vercel preview URLs are the only staging environment.
These URLs are unique per pull request (e.g. `https://canary-abc123.vercel.app`), so they cannot be enumerated in the `ALLOWED_ORIGINS` list. 
Instead, `CORSMiddleware` is configured with `allow_origin_regex` to match the predictable Vercel subdomain pattern:

```
https://canary-.*-sy8lows-projects\.vercel\.app
```

The `ALLOWED_ORIGINS` variable continues to hold the explicit whitelist for `localhost:5030` (dev) and the stable production URL.

### CI pipeline
A GitHub Actions workflow must run on every pull request and report a status check. It runs:
- **Frontend:** TypeScript compiler check and ESLint
- **Backend:** Ruff lint and format check
- **Backend-deploy:** Successful deployment to Railway

Merging to `main` is blocked until this check passes.

### Healthy deployment
Vercel integrates with GitHub Actions, so a successful deployment becomes a reportable status check that can be required before merge.

### Code scanning
GitHub CodeQL and Dependabot are enabled on the repository to surface security vulnerabilities in code and dependencies respectively.