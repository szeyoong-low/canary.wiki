Read [Automated Infrastructure-as-Code provisioning](https://github.com/szeyoong-low/canary/wiki/Automated-Infrastructure-as-Code-provisioning) to see how I use this DevOps workflow to provision infrastructure.

## Decision
- Adopt [trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development) implemented with [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- Use GitHub's "Require linear history" branch protection rule to disable merge commits on `main`
- Merge all pull requests into `main` via squash merge
- Delete merged or closed branches

## Context
This is a solo project. I want to:
- Maintain a clean, linear git history
- Protect production with mandatory CI and deployment gates
- Minimise unnecessary process overhead

## Reasoning
### GitHub Flow over GitFlow
GitFlow uses a permanent `staging` branch as a staging ground: features merge into `staging`, then `staging` merges into `main` for a release. This means two pull requests per feature, which is helpful for teams coordinating parallel work.

GitHub Flow removes the intermediate branch. A short-lived feature branch is cut from `main`, developed, and merged back via a single pull request once CI passes and the deployment is healthy.

### Linear history
This keeps `git log` on `main` readable as a sequential list of meaningful changes rather than a tangle of merge commits. The graph will also be much easier to follow.

As a bonus, this makes it easy to do versioned releases later on.

### Squash merge
There are two strategies that satisfy linear history.

- Rebase merge preserves every individual commit from the feature branch, replaying them one-by-one on top of `main`. This is valuable when branch commits tell a coherent story worth keeping in the permanent record. In practice, feature branches on a solo learning project accumulate WIP commits (e.g. "fix", "revert", "style") that carry no long-term value. Rebase merge would surface these on `main` permanently.

- Squash merge collapses the entire feature branch into a single commit on `main`. The branch history is discarded and the author writes one meaningful commit message at merge time. The result is a `main` history that reads as a clean, one-entry-per-feature changelog.

### Deleting stale branches
My personal experience gave me a strong distaste for spaghetti tangles of stale branches. If the reasoning behind a specific intermediate change is ever needed, it can be recovered from the pull request tied to the branch as GitHub retains individual commits and discussions.

## Consequences
### Feature branches
- Feature branches can be committed to freely, encouraging experimentation. However, they should be constrained to a single atomic feature.
- I'm fine with using `force-with-lease` on feature branches to amend commits
- One meaningful commit message describing the feature must be written per pull request at merge time. The pull request and architectural discussion are where more interesting discussions of design choices can be found.

### Branch protections on `main`
- Require a pull request before merging (no direct pushes)
- Require code checks and deployments to succeed
- Require linear history