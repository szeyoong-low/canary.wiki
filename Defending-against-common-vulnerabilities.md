### [Supply chain attacks](https://www.cloudflare.com/learning/security/what-is-a-supply-chain-attack/) - Dependabot
Version updates are [grouped by risk](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/optimizing-pr-creation-version-updates#prioritizing-meaningful-updates):

- Minor + patch (semver means that they are backward-compatible)
- Major (ungrouped, read the changelogs!)
- Security updates (ungrouped, merge them ASAP)

I decided to treat major updates to development dependencies the same as major updates to production ones. In practice, they are equally important. For example, the TypeScript update from 6->7 breaking ESLint will snarl DevOps.

I will not [group across package managers](https://docs.github.com/en/code-security/concepts/supply-chain-security/multi-ecosystem-updates) as it is only possible to [create groups via patterns](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configuring-multi-ecosystem-updates).

Problematic version updates should be ignored explicitly in the Dependabot config.

To guard against [potential bot mistakes](https://github.com/szeyoong-low/canary/pull/106), I set myself as a [CODEOWNER](https://github.blog/changelog/2025-04-29-dependabot-reviewers-configuration-option-being-replaced-by-code-owners/) and added a branch protection rule to require approvals from code owners.

### Code scanning
GitHub CodeQL is enabled on the repository to surface security vulnerabilities in code.
