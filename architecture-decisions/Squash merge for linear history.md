# Squash merge for linear history

## Decision
Use GitHub's "Require linear history" branch protection rule to disable merge commits on `main`.
Merge all pull requests into `main` via squash merge.

## Reasoning
### Linear history
This keeps `git log` on `main` readable as a sequential list of meaningful changes rather than a tangle of merge commits.
This makes it easy to do versioned releases later on.

### Squash merge
There are two strategies that satisfy linear history.

Rebase merge preserves every individual commit from the feature branch, replaying them one-by-one on top of `main`.
This is valuable when branch commits tell a coherent story worth keeping in the permanent record.

In practice, feature branches on a solo learning project accumulate WIP commits (e.g. "fix", "revert") that carry no
long-term value. Rebase merge would surface these on `main` permanently.

Squash merge collapses the entire feature branch into a single commit on `main`.
The branch history is discarded and the author writes one meaningful commit message at merge time.
The result is a `main` history that reads as a clean, one-entry-per-feature changelog.

## Consequences
- Feature branches can be committed to freely, encouraging experimentation. However, they should be constrained to a single atomic feature.
- One meaningful commit message must be written per pull request at merge time. The pull request will contain more detailed information.

## Trade-offs accepted
If the reasoning behind a specific intermediate change is ever needed, it must be recovered from the pull request itself (GitHub retains PR discussion after merge, and optionally the branch).

## Revisit if
Linearity unduly slows down development and creates unnecessary complexity due to the need to rebase. That being said, it is important to get used to a popular way of using Git.
