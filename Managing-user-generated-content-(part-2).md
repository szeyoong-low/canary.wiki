## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is to provide a [report-like experience](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) for users. This requires implementing [authentication and authorisation](https://github.com/szeyoong-low/canary/issues/7).

This article is focused on the authentication and authorisation processes. Read [Part 1](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-(part-1)) for details about the database.

## Authentication and Authorisation

### Managed over self-hosted auth
[BetterAuth] allows me to self-host auth conveniently, but the catch is that it's a TypeScript library (why?!). There are no good equivalents for Python and I'd rather not hand-roll it as auth is a massive security surface that is largely a solved problem.

### Alternative considered: Cognito
AWS's [Cognito](https://aws.amazon.com/cognito/) has two issues:

- Auth provider lock-in is quite inevitable, but this is especially the case with Cognito. Cognito doesn't allow [exporting password hashes](https://www.propelauth.com/post/checklist-for-auth-migrations#do-you-have-user-ids-in-your-database-already-would-you-prefer-to-keep-those-ids-or-potentially-change-them), so all users will need to change their passwords. Nonetheless, the coupling will be less severe than if I used platform-level plug-and-play integrations like [Neon-BetterAuth](https://neon.com/docs/neon-auth/overview) or [Supabase Auth](https://supabase.com/auth).

- Cognito has a [very bad rep](https://www.reddit.com/r/aws/comments/znudmn/what_do_you_use_for_auth_is_cognito_any_good/). However, most of these concern enterprise-grade features like hosted-UI customisation, SAML/enterprise federation quirks, and custom auth flows requiring Lambda triggers.

The auth flow is also no different than using any other managed provider as there's no VPC endpoint for Cognito user pools.

The saving grace for Cognito is that it is [free](https://aws.amazon.com/cognito/pricing/), can be managed without click-ops through [Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_identity_provider), and is fully managed.

### Auth0 for authentication
Guess who else is [free](https://auth0.com/pricing), [manageable through Terraform](https://registry.terraform.io/providers/auth0/auth0/latest/docs), and is fully managed?

Okta's Auth0! It also allows me to use my own domain for Auth and customise the login page.

### Lock-in mitigation
Accepting a managed provider means that they own the user table and I only get their user IDs.

- Provision the local User row just-in-time on the first authenticated request. Don't wire triggers that write into your database.
- I will store the Auth0 subject as a separate unique, immutable column, and use my `user_id` for all authorisation.

### Authentication: JSON web tokens
Validate in FastAPI middleware (~30 lines with PyJWT + a cached JWKS fetch). Will cross the bridge when I come to it.

### Authorisation
FastAPI dependency resolving the role from the user and report, and every route declares its required role.