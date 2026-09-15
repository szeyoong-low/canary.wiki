## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is to provide a [report-like experience](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) for users. This requires implementing [authentication and authorisation](https://github.com/szeyoong-low/canary/issues/7).

This article is focused on the authentication and authorisation processes. Read [Part 1](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database) for details about the database.

## Managed over self-hosted auth
[BetterAuth] allows me to self-host auth conveniently, but the catch is that it's a TypeScript library (why?!). There are no good equivalents for Python and I'd rather not hand-roll it as auth is a massive security surface that is largely a solved problem.

### Alternative considered: Cognito
AWS's [Cognito](https://aws.amazon.com/cognito/) has two issues:

- Auth provider lock-in is quite inevitable, but this is especially the case with Cognito. Cognito doesn't allow [exporting password hashes](https://www.propelauth.com/post/checklist-for-auth-migrations#do-you-have-user-ids-in-your-database-already-would-you-prefer-to-keep-those-ids-or-potentially-change-them), so all users will need to change their passwords. Nonetheless, the coupling will be less severe than if I used platform-level plug-and-play integrations like [Neon-BetterAuth](https://neon.com/docs/neon-auth/overview) or [Supabase Auth](https://supabase.com/auth).

- Cognito has a [very bad rep](https://www.reddit.com/r/aws/comments/znudmn/what_do_you_use_for_auth_is_cognito_any_good/). However, most of these concern enterprise-grade features like hosted-UI customisation, SAML/enterprise federation quirks, and custom auth flows requiring Lambda triggers.

The auth flow is also no different than using any other managed provider as there's no VPC endpoint for Cognito user pools.

The saving grace for Cognito is that it is [free](https://aws.amazon.com/cognito/pricing/), can be managed without click-ops through [Terraform](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/cognito_identity_provider), and is fully managed.

### Auth0 for authentication
Guess who else is [free](https://auth0.com/pricing), [manageable through Terraform](https://registry.terraform.io/providers/auth0/auth0/latest/docs), and is fully managed?

Okta's Auth0! It also allows me to use my own domain for managed auth pages and customise the UI.

### Lock-in mitigation
Accepting a managed provider means that they own the user table and I only get their user IDs.

- Provision the local User row just-in-time on the first authenticated request. Don't wire triggers that write into your database.
- I will store the Auth0 subject as a separate unique, immutable column, and use my `user_id` for all authorisation.

### Global auth provider
Counterintuitive as it sounds, it is safe to share a single auth provider across all environments. All I'm using it for is authentication (the "subject" I'm getting back). App logic and user data are handled by the backend and database in each environment.

## Authentication with [JSON web tokens](https://auth0.com/docs/secure/tokens/json-web-tokens)
### [JWT claims](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-token-claims) presented to the backend
- Subject: The user who logged in
- Audience: Who the token is meant for and who the subject hands it to for self-identification (the backend)
- Issuer: Who issues the token and can verify it by giving you their [public key](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-key-sets) (Auth0, wrapped with a custom domain)
- Custom claims: The subject's personal details like username and email

### [Authentication flow with Proof Key for Code Exchange (PKCE)](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce)
Public clients like my frontend run in the browser, so it cannot hold a secret and cannot be the thing that proves it is trusted.

#### Minting the [access token](https://auth0.com/blog/refresh-tokens-what-are-they-and-when-to-use-them/)
1. The user clicks "Sign in"

2. Before redirecting, the client generates a random `code_verifier`, keeps it in memory, and sends only its SHA256 hash (the `code_challenge`) along with the redirect. Auth0 stores that hash against this login attempt.

3. The user authenticates at `auth.canary.markets`, which is just an CNAME alias for Auth0's authentication page. My frontend never sees a credential.

4. My [Auth0 Action](https://auth0.com/docs/customize/actions/actions-overview) copies claims from the identity token into the access token after the credentials are verified but before signing.

5. Auth0 redirects to the callback URL with a short-lived authorization code in a URL.

6. The client exchanges the code for tokens by sending the original `code_verifier` in a direct back-channel call. Auth0 hashes it and compares against what it stored in step 2. This makes the browser leak in step 5 harmless as an attacker who scrapes the code cannot produce the verifier (hashes cannot be reversed).

7. The client receives the JWTs signed by the issuer (Auth0):

    | Token | Audience | Purpose |
    |---|---|---|
    | ID token | Frontend | Who the user is, for rendering. Never sent to my backend |
    | Access token | Backend (`aud`) | The bearer credential, [base64-encoded](https://www.jwt.io/), sent as `Authorization: Bearer ...` |
    | Refresh token | Frontend | Regenerates access tokens so the session survives the access token's lifetime without another login |

    I store the display name in my database so that I can allow users to change it on my end.

#### Using the access token
1. The client sends the access token with every request to the backend.

2. The backend verifies the signature: A JWT is signed (not encrypted) and verification proves the token came from the issuer and was not tampered with. The backend fetches Auth0's [public keys](https://auth0.com/docs/secure/tokens/json-web-tokens/json-web-key-sets) once and caches them, refetching only when it sees an unfamiliar key ID.

3. The `sub` is deemed trustworthy and just-in-time provisioning maps it to a local `user_id`, which everything downstream uses for authorisation

#### Validating the access token with dependency injection
> TODO: justify
> TODO: What is the tiered cache?

#### What to validate
- algorithms=["RS256"]. A mismatch is a sign of a confusion attack where an attacker signs with HS256 using the public key as the HMAC secret
- Signature against the JWKS key matching the token's `kid`
- Audience
- Issuer: `https://{domain}/` (trailing slash included)
- exp/nbf: PyJWT does this by default

Any failures return `401 Unauthorised` with the header `WWW-Authenticate: Bearer header`

### Just-in-time user provisioning
After the subject is resolved, the dependency resolver checks the database to find an active user that holds it. On misses, it will provision a new user (unless there is an inactive user, whereby it will reactivate it).

I will read-then-write instead of unconditionally upserting. As written, provisioning a user sets the display name, but calling it on every request means a write per request, which creates a dead tuple each time and it makes every read path take a row lock. With our approach, `SELECT` on the unique index is cheap while the write happens on first login only.

### OAuth providers
LinkedIn, Google, Microsoft, GitHub
> How can we have unified identity? 

Google would need an OAuth client registered in the Google Cloud console first, because Auth0's shared development keys are rate limited and refuse to serve a custom domain.

### Bootstrapping
The Auth0 provider authenticates with an M2M application that has the Management API grants. That app can't be created by Terraform because Terraform needs it to exist to run. I created it by hand in the Auth0 dashboard and stored the secrets as sensitive HCP workspace variables.

### Seed database instances
Automation is key. When I built [my project with a Strapi backend](https://github.com/szeyoong-low/diner2050), I had to seed the database by hand. Ridiculous! Now that I fully control the database, I will never allow this abomination.

The script should be idempotent and run manually by admins. It is not run on first migration so that new deploys don't keep trying to re-seed the database unnecessarily. It should be a recovery operation that is always safe to be run: it writes what is missing but never reconciles what is present.

The need to create the first human admin makes for hands down the strangest bootstrap I've ever done. I need an Auth0 subject for myself, so I need to log in, get my user profile created by JIT provisioning, and then run the seed script. `seed_user` will find me and no-op.

The module is `backend.seed`, so the repository root has to be on `sys.path` for the package to resolve. The working directory has to stay `backend/` at the same time because the settings classes look for `.env` relative to it.

```bash
# Local, from backend/
SEED_ADMIN_SUBJECT='<auth0|...>' PYTHONPATH=.. uv run python -m backend.seed
```

The database is in private subnets with no internet route, so seeding has to run from inside the VPC. I need to create a one-off ECS task on the existing task definition with `CMD` overridden. The container entrypoint can't be overridden, so a no-op migration will run first.

Everything else the seed needs is already in the task definition, including the owner credentials it connects with, so the override carries only two variables. Development and production then differ by one value: the Terraform workspace name, which is the suffix on every resource.

```bash
# Local, from backend/
SEED_ENVIRONMENT="production" SEED_ADMIN_SUBJECT='<auth0|...>' ./seed/seed-remote.sh
```

The output goes to the same CloudWatch log group as the service, under the backend stream prefix. We follow the logs as `run-task` returns as soon as the task is accepted.

If the task roles have been dropped and recreated, the running Fargate tasks are still holding the old credentials and need to be replaced to pick up the new ones. `SEED_FORCE_REDEPLOY` asks the script to do that after seeding. It is opt-in because forcing a new deployment restarts every running task, which is a deliberate act rather than something seeding should do on its own.

```bash
# Local, from backend/
SEED_ENVIRONMENT="production" SEED_ADMIN_SUBJECT='<auth0|...>' \
  SEED_FORCE_REDEPLOY=true ./seed/seed-remote.sh
```

> TODO: Consider whether migration should be done like this too

### User experience
The home page is both the login entry point and the callback landing page.

```mermaid
sequenceDiagram
    participant home
    participant auth0
    
    home ->> auth0: `loginWithRedirect()` to Universal Login
    auth0 ->> home: callback to `/?code=...&state=...`
    home ->> auth0: Auth0Provider exchanges the code (isLoading=true meanwhile)
    auth0 ->> home: isAuthenticated=true, URL cleaned
```

## Authorisation
Each endpoint will resolve the user's effective role and compare it against its own role guards.