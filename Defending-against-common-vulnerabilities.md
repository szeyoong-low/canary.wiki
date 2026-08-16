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
Configures a trust relationship between AWS and HCP Terraform, so that no long-term credentials need to be stored anywhere.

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