Read [Observability and performance monitoring](https://github.com/szeyoong-low/canary/wiki/Observability-and-performance-monitoring) about how logs are maintained.

## Escalation of privileges
### Principle of least privilege - Identity and Access Management user groups
The first thing I did is to set up [IAM users](https://medium.com/@saivaraprasadb/stop-being-a-noob-the-real-way-to-set-up-your-aws-account-without-breaking-everything-2d8ce9579c17) and get off the root user account. I created an admin account group and a developer account group, the former with `AdministratorAccess` permissions and the latter with no permissions attached so that I can zero-base the privileges accorded to it.

### Permission boundaries
The [bootstrap roles](https://github.com/szeyoong-low/canary/wiki/Automated-Infrastructure-as-Code-provisioning) are only meant to read OIDC providers, manage roles assumed by HCP Terraform, and manage policies attached to them. It can be exploited in an [escalation of privileges attack](https://rhinosecuritylabs.com/aws/aws-privilege-escalation-methods-mitigation/) to create and assume super-user roles to perform malicious activities. To prevent this, I created one [permissions boundary](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) for the bootstrap roles and another that is stamped onto every role it creates (those assumed by workspaces to manage resources).

Permissions boundaries define the ceiling of the permissions an entity can assume but don't grant anything. They must be used in concert with identity-based policies to determine the [effective permissions](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) accorded to an entity, which is the intersection of the two.

- The bootstrap boundary along defines what it needs for its job and denies risky actions, and is in effect once a policy is attached to the bootstrap OIDC roles.
    - Every role it touches must be prefixed with `hcp-terraform-` and every policy it creates for these roles must be prefixed with `canary-` (these allow HCP Terraform to manage infrastructure, so they effectively govern all my project's interactions with AWS). The latter prevents it from managing roles outside of the project such as those used for account administration.
    - It denies all IAM actions on the bootstrap role, the boundary policies, and the OIDC providers (so that it cannot manipulate trust relationships)

- The workspace boundary is just a guardrail (explicit denies and a blanket allow - necessary otherwise no actions can be taken at all since effective permissions is an intersection)
    - Inherited by any principal it creates to prevent leaks
    - May not remove this boundary
    - May not manage accounts, organisations, OIDC or SAML providers, or audit logs.
    - May not manage the HCP Terraform OIDC roles or permission boundaries
    - May not pass privileged roles to services not bounded by the workspace boundary so that they are agents in an escalation of privileges attack. ([Service-linked roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_create-service-linked-role.html) cannot have a permissions boundary but are managed by AWS)

This pattern is documented in [AWS's guidance](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)

Note that there is a false positive security warning in the console about the wildcard allow. This is deliberate as this policy is only to be used as a boundary.

With this guardrail, I can grant it `IAMFullAccess` as it is effectively capped to the boundary. Enumerating the exact roles it needs as just an identity policy instead of as a boundary is dangerous as the permissions it has may enable it to escalate its privileges.

It will also be safe for the bootstrap roles and policies attached (but not the boundaries - which will be managed through the console). The only risk is that a mistake locks bootstrap out, which is rare (ideally, bootstrap shouldn't change) and recoverable through the console. The policy attachments are checked to be exclusive.

### Attribute-based access control
> This is suspended as three policies are overly restrictive. DenyUntaggedResourceCreation allows the VPC to be created but not subnets. DenyCrossEnvironmentResourceAccess and DenyForeignEnvironmentTagOnCreation cause full failures.
> Also, investigate potential global tag loophole

Resources will be distinguished with environment tags and access will be managed with [Attribute-based access control](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_attribute-based-access-control.html). This ensures that resources created by each environment can only be managed by that environment's OIDC role.

For apply roles (not plan roles which are read-only), we check that the resource's environment tag matches the principal's own tag. On creation, there's no tag to match yet, so we instead enforce that the principal applies the correct tag.

I will implement it as a deny-based guardrail instead of a whitelist.

- It is cumbersome to have to enumerate all the resouces a workspace is allowed to manage to avoid wildcarded permissions.

- Plenty of actions don't support `aws:ResourceTag`. These will fail silently. In a deny-based policy, we can choose to compare only if it is supported so that it is skipped. We must also deny untagging the environment tag to prevent this loophole from being exploited.

A catch is that since every ephemeral development environment shares the same role, they can modify each other's resources. This is not a major concern as the main objective is to fence off production. Dynamic role creation will be very messy.

An open loophole is replace-style tagging APIs (`s3:PutBucketTagging`, and others that overwrite the whole tag set rather than deleting named keys) can drop environment by simply omitting it. `aws:TagKeys` then never contains environment, so this statement doesn't fire. I will look into this later.

### GitHub Actions permission delegation
I denied all set workflow-level permissions and required every job to opt in to exactly what it needs, so a new job added
later starts with no access rather than inheriting the repository default.

## [Supply chain attacks](https://www.cloudflare.com/learning/security/what-is-a-supply-chain-attack/)
### Dependabot
> Investigate [status check exemption issue](https://github.com/szeyoong-low/canary/issues/139)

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
I will manage the entries with Terraform. Of course, I'm not going to have secrets lying around in my Terraform modules. I will inject them as a mapping through a sensitive Terraform variable, separate for production and development. They'll appear verbatim in Terraform state, but since I host state in HCP Terraform, I'm good on this.

[Secrets cost money](https://aws.amazon.com/secrets-manager/pricing/), but multiple key-value pairs can be stored in a single secret in JSON format. I will make every environment value a secret then. In this case, secrets will be dirt cheap. I will also delete the secrets of the development environments immediately. I will just leave encryption as AWS-managed.

### Key separation and rotation
- OpenRouter keys are rotated regularly
- I keep development and production keys separate so that I can apply different cost guardrails and limit the impact of a single key being stolen.

## Infrastructure vulnerabilities
### [Checkov](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/centralized-custom-checkov-scanning.html)
> TODO

## Network vulnerabilities
### [Request smuggling](https://portswigger.net/web-security/request-smuggling)
The load balancer rejects rather than forwards malformed headers which may be read differently by the backend server.

### Virtual private cloud
- [Managing user generated content with a database](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database)
- [Containerised backend server](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server)

### Authentication
[Identity and access management](https://github.com/szeyoong-low/canary/wiki/Identity-and-access-management)

### Rate limiting
Currently done as a rule on Cloudflare's WAF. Bar is set to 30 requests per minute.

### Distributed denial-of-service attacks and bot mitigation
Cloudflare's Web Application Firewall rules take care of this for both the frontend and backend.

### Bot Fight Mode - unable to exempt health checks
CI/CD runners in data centres cannot get pass Bot challenges. The only way out is to disable Cloudflare's [Bot Fight Mode](https://developers.cloudflare.com/bots/get-started/bot-fight-mode/) as it is a blunt tool that allows no exemptions, even through WAF rules. Removing this protection leaves me exposed to a Pandora's box of vulnerabilities, so I will do health checks manually instead (I always do them anyways).

## Script injection
When writing GitHub Actions, I naively interpolated externally-supplied variables into scripts. I later closed this vulnerability by passing them through intermediate environment variables so that they are treated as [literal strings](https://docs.github.com/en/actions/concepts/security/script-injections) instead of executable code.

## Prompt injection
> TODO

- Current mitigations: OpenRouter automatic censoring redact PII and prompt injection patterns

- Prompt injection is not a serious security concern the tools are a limited set that do not effect anything risky and their inputs are validated with Pydantic. The results of tool calls are directly returned to users, so they do not return to the models as poisoned context.

- Long prompts are truncated, which limits the sophistication of prompt injection attacks

## Future directions
Security is worth a serious look sometime soon.
- [Security and code quality](https://docs.github.com/en/code-security)
- [Secure your secrets](https://docs.github.com/en/code-security/how-tos/secure-your-secrets)
- [Find and fix code vulnerabilities](https://docs.github.com/en/code-security/how-tos/find-and-fix-code-vulnerabilities)
- [Secure your supply chain](https://docs.github.com/en/code-security/how-tos/secure-your-supply-chain)
- [Maintain quality code](https://docs.github.com/en/code-security/how-tos/maintain-quality-code)
- [LLM risks](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)