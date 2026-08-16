## Principle of least privilege
### Identity and Access Management user groups
The first thing I did is to set up [IAM users](https://medium.com/@saivaraprasadb/stop-being-a-noob-the-real-way-to-set-up-your-aws-account-without-breaking-everything-2d8ce9579c17) and get off the root user account. I created an admin account group and a developer account group, the former with `AdministratorAccess` permissions and the latter with no permissions attached so that I can zero-base the privileges accorded to it.

## [Supply chain attacks](https://www.cloudflare.com/learning/security/what-is-a-supply-chain-attack/)
### Dependabot
Version updates are [grouped by risk](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/optimizing-pr-creation-version-updates#prioritizing-meaningful-updates):

- Minor + patch (semver means that they are backward-compatible)
- Major (ungrouped, read the changelogs!)
- Security updates (ungrouped, merge them ASAP)

I decided to treat major updates to development dependencies the same as major updates to runtime ones. In practice, they are equally important. For example, the TypeScript update from 6->7 breaking ESLint will snarl DevOps.

I will not [group across package managers](https://docs.github.com/en/code-security/concepts/supply-chain-security/multi-ecosystem-updates) as it is only possible to [create groups via patterns](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain/secure-your-dependencies/configuring-multi-ecosystem-updates).

Problematic version updates should be ignored explicitly in the Dependabot config.

To guard against [potential bot mistakes](https://github.com/szeyoong-low/canary/pull/106), I set myself as a [CODEOWNER](https://github.blog/changelog/2025-04-29-dependabot-reviewers-configuration-option-being-replaced-by-code-owners/) and added a branch protection rule to require approvals from code owners.

### Scanning dependencies
A GitHub Actions workflow has been added to run [checks for vulnerabilities in dependencies](https://github.com/actions/dependency-review-action).

## General code vulnerabilities
[GitHub CodeQL](https://codeql.github.com/docs/) is enabled on the repository to surface security vulnerabilities in code.

## Secret leaks
### [HCP dynamic credentials](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials)
Configures a trust relationship between AWS and HCP Terraform, so that no long-term credentials need to be stored anywhere. I set up separate roles for planning and applying with [the new quick setup feature](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/aws-configuration/quick-setup). In keeping with the principle of least privilege, I will zero-base the policies attached to them. This can be done conveniently with [IAM's access analyser policy generation feature](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-generation.html). I considered giving `ReadOnlyAccess` to the planning role, but I found it to be overly broad as it covers every service under the sun even though I will only use a dozen of them.

### [Secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
Automatically enabled on all public repositories.

### Secret Manager
See [Infrastructure deep dive](https://github.com/szeyoong-low/canary/wiki/Infrastructure-deep-dive)

## Infrastructure vulnerabilities
### [Checkov](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/centralized-custom-checkov-scanning.html)

## Unauthorised access
### Virtual private cloud and firewall
See [Infrastructure deep dive](https://github.com/szeyoong-low/canary/wiki/Infrastructure-deep-dive)

### Authentication + rate limiting + user credits

## Distributed denial-of-service attacks
Cloudflare, AWS Shield

## Prompt injection

## SQL injection

## Future directions
Security is worth a serious look sometime soon.
- [Security and code quality](https://docs.github.com/en/code-security)
- [Secure your secrets](https://docs.github.com/en/code-security/how-tos/secure-your-secrets)
- [Find and fix code vulnerabilities](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities)
- [Secure your supply chain](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain)
- [Maintain quality code](https://docs.github.com/en/code-security/how-tos/maintain-quality-code)
- [LLM risks](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)