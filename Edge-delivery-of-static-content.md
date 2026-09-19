Read about interactions with the backend: [Server state synchronisation using client cache](https://github.com/szeyoong-low/canary/wiki/Server-state-synchronisation-using-client-cache)

## Decisions
- Manage DNS records through Terraform
- Continue using Cloudflare's DNS, CDN, and reverse proxying
- Store and serve static content using Cloudflare Workers
- Build static assets once and promote

## Context
- I currently use Cloudflare's DNS, CDN, and reverse proxying for my Vercel-hosted frontend, managed through the console (yikes). The latter two come with the former.
- CNAME records associate my custom domains with Vercel and Railway domains.

## Manage DNS records through Terraform
As a first step towards eliminating console use, I will import the existing records to the Terraform workspace housing my global environment.

## Cloudflare over AWS CloudFront
### Complete decoupling from VPC architecture
Note that no matter which option I choose, the frontend can be considered completely separately from the backend, which hosted in a VPC.

### Reverse proxy, DNS, CDN
Not too different as far as I can tell.

| Metric | [AWS CloudFront](https://aws.amazon.com/cloudfront/pricing/?nc=sn&loc=3) | [Cloudflare](https://www.cloudflare.com/plans/#application-services) |
|---|---|---|
| Pricing | Free [(yes, no overage)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/flat-rate-pricing-plan.html?refid=bdbb278d-6d78-4cd9-9c3b-82aca1fe11a5#usage-allowance) | Free |
| Domain name service | ✓ | ✓ |
| Simple DDoS protection | ✓ | ✓ |
| Content deliver network | ✓ | ✓ |
| Web application firewall | ✓ (common threats) | ✓ |
| WAF rules | 5 | Free ones |
| Included storage | 5GB (S3) | [10GB (R2 free)](https://developers.cloudflare.com/r2/pricing/) |
| Requests | 1M | ? |
| Data transfer | 100GB | Free egress to the internet |
| Bot mitigation | X | Simple bots |
| [SSL/TLS certificate](https://aws.amazon.com/compare/the-difference-between-ssl-and-tls/) | ✓ | ✓ |

### Storing static assets
Cloudflare's R2 is an [S3-compatible object storage solution](https://www.cloudflare.com/developer-platform/use-cases/s3-compatible-object-storage/). This means that it is easy to switch between the two. Both can be managed via Terraform.

[R2](https://developers.cloudflare.com/r2/pricing/)'s pricing is more competitive than [S3](https://aws.amazon.com/s3/pricing/).
- 10GB of storage is free and AWS charges a higher per-GB rate
- 1 million mutating requests are free and AWS charges more per-million afterwards
- Egress is completely free (though the same is effectively true of AWS: 100GB is free. I wonder why.)

Egress fees rule out proxying S3 with CloudFront as it incurs origin egress fees on cache misses. Using R2 or a single provider does not (in-house traffic).

### Access control
Mixing cloud providers creates an origin-access problem. I need to either make my bucket public (horrible, anyone can bypass my reverse proxy/WAF/cache to hit my bucket's origin directly and rack up egress cost) and restrict it to Cloudflare's IP ranges with a bucket policy (possible with a [data source](https://registry.terraform.io/providers/cloudflare/cloudflare/latest/docs/data-sources/ip_ranges), but can drift silently between applies), or use a secret header (which requires an ALB or Lambda to inspect traffic). Cloudflare's [Cloud connector](https://developers.cloudflare.com/rules/cloud-connector/) it is still in beta and still requires a public bucket.

Using a single provider avoids such hacks and vulnerabilities.
- [CloudFront's OAC](https://aws.amazon.com/blogs/networking-and-content-delivery/amazon-cloudfront-introduces-origin-access-control-oac/) is a first-class managed solution that allows me to keep my S3 bucket fully private.

- Cloudflare eliminates this headache. With S3 there are two hostnames: the bucket endpoint and the CloudFront one. With R2, I can bind a custom domain. There is no way to end run the proxy. Read on to see how the security implications are mitigated.

### Workers static assets
Cloudflare even provides an option that is [highly similar to Vercel](https://developers.cloudflare.com/workers/static-assets/). All that is needed is an extra Worker to act as a lightweight web server, and most of the work will be abstracted away behind a simple CLI API.

While I would prefer promoting builds and using a more cloud-agnostic way that I can migrate to AWS if I choose to, I realised that hand rolling is not as straightforward as I imagined and risks causing severe delays to my go-live plans.

> TODO: add research here

It is regrettable that I barely understood how my frontend worked when I deployed it using the abstractions that Vercel offered. But I think Cloudflare Workers is a helpful stepping stone.

The Workers free plan [is more than enough for my needs](https://developers.cloudflare.com/workers/platform/limits/). Static asset requests are free.

## Artifact lifecycle managed with Cloudflare Workers
### Abstractions provided
- Immutable, versioned deployments with atomic promotion and instant rollback (pointer model)
- Per-PR preview URLs
- Storage of static assets, binding with domain name, data lifecycle management

### Injecting environment variables
To make artifacts environment-independent, I will stop using `VITE_*` environment variables as they are inlined at build time. Instead, I will use the Cloudflare Worker to inject them at runtime. Cloudflare provides a `HTMLRewriter` on the `index.html` response, which I can use to inject a script into `<head>`. `HTMLRewriter` streams the file (which is already extremely tiny since everything lives in the JavaScript bundle).

These values can be determined from the request hostname via a mapping. For production, this will always be the custom domain for backend. For development, this will be derived from the environment (`dev-n-canary.low-szeyoong.workers.dev` -> `dev-n-api.canary.markets`). They are not secret as anything that reaches a browser is public. Thus, only one worker is needed.

What if I want to set environment variables in the true sense of the word? The way it works with Workers is that they all go into `wrangler.toml`. Still, only one worker is needed.

### Build on GitHub Actions runner
A job will transpile and bundle the HTML, CSS, and JavaScript using Vite. This is free-of-charge for public repos. A nice side effect is that build logs are free.

I will use Cloudflare's Vite plugin. It replaces Vite's Node-based dev server with `workerd` (the real Cloudflare runtime) via Vite's Environment API. This runs the Worker code in dev exactly as it will in production, while keeping HMR for the React side. `vite build` then emits the Worker bundle + assets in the layout Wrangler expects.

### Development previews
- `wrangler versions upload --tag <git-sha> --preview-alias dev-<n>` pushes an immutable, environment-independent artifact to a central repository (managed by Cloudflare).
    - This gives me a consistent, custom preview URL at `dev-<n>-<worker-name>.<subdomain>.workers.dev`, which is important so that I can use a Regex pattern to allow only my development branch origins in the backend CORS middleware.
    - This also gives me one Worker and many versions. Version retention is managed by Cloudflare.
    - The trade-off is that bindings and environment variables are part of the version. This is not a concern as explained above.
    - I will tag versions with the Git commit SHA. This gives me a constant ID to deploy and rollback to.

> TODO: only do this on first push or if there are changes to the frontend directory

### Atomic promotion to production
`wrangler versions deploy --version-tag <git-sha>` promotes an artifact to production. There is already a concurrency group guarding the production deployment workflow.

### Status checks
For both development and production, add a health check as a new job. Just check that a `status=200` is returned when hitting the home page.

> Later: scheduled health checks

### Instant rollback
> TODO: `wrangler versions deploy <older-tag>` moves the pointer to the version to roll back to.

### Trade-offs accepted temporarily
> Credential isolation is weaker: one CLOUDFLARE_API_TOKEN repo secret can deploy both prod and previews, so a malicious PR-triggered workflow could reach production. The mitigation is pull_request_target hygiene / environment-scoped secrets / separate scoped tokens.
> Anyone can hit development URLs: Cloudflare access
> Simplicity with bucket per environment, but introduces race condition. Can revisit this.

## Manage the worker on Terraform
If it is a `cloudflare_workers_script`, it will own the bundle. This means every `wrangler deploy` causes drift, and `terraform apply` will just roll back new promotions. I will manage only the worker container as `cloudflare_worker` and its custom domain as `cloudflare_workers_custom_domain`. This is the [pattern endorsed by Cloudflare](https://developers.cloudflare.com/workers/platform/infrastructure-as-code/).

## Cache control
> TODO: Override with a _headers file rather than setting headers in code.
> TODO: Stop Cloudflare from rejecting GitHub Actions bot

Vite emits content-hashed asset filenames (JavaScript and CSS), while index.html is unhashed. This gives us nice caching behaviour without having to purge files on promotion.

| Path class | Header | Reasoning |
| `/assets/*`, `/public/*` | public, max-age=31536000, immutable | Filenames are content-hashed |
| `index.html` | no-cache, ETag | Revalidate with origin server on every load, 304 when unchanged |

## Optimisation: tree shaking
> TODO: Zod, ECharts

## References
- [Cloudflare vs. AWS: when to replace, when to combine, and what the architecture looks like](https://www.justaftermidnight247.com/insights/cloudflare-vs-aws-when-to-replace-when-to-combine-and-what-the-architecture-looks-like/)
- [Deploying a Production-Ready Static Frontend on AWS S3, CodePipeline, and Cloudflare](https://hbayraktar.medium.com/deploying-modern-frontend-applications-with-aws-s3-codepipeline-and-cloudflare-6d05d7268051)