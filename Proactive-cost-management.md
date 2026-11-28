## Montly operational cost breakdown
| Provider | Service | Pricing scheme | Estimated monthly cost | Cost levers |
|---|---|---|---|---|
| Cloudflare | Workers (edge compute) | [Free tier](https://developers.cloudflare.com/workers/platform/limits/) | $0 | - |
| Cloudflare | Frontend bundle storage | [Free tier](https://developers.cloudflare.com/workers/platform/limits/) | $0 | - |
| Cloudflare | Domain Name Server | [Free tier](https://www.cloudflare.com/plans/#application-services) | $0 | - |
| Cloudflare | Universal TLS Certificate | [Free tier](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/) | $0 | - |
| Cloudflare | Content Delivery Network | [Free tier](https://www.cloudflare.com/plans/#application-services) | $0 | - |
| Cloudflare | Frontend Web Application Firewall, DDoS protection, bot mitigation | [Free tier](https://www.cloudflare.com/plans/#application-services) | $0 | - |
| Cloudflare | Frontend and backend reverse proxying | [Free tier](https://www.cloudflare.com/plans/#application-services) | $0 | - |
| Hashicorp | HCP Terraform | [Free tier](https://www.hashicorp.com/en/pricing) | $0 | - |
| AWS | Elastic Container Registry | [Variable](https://aws.amazon.com/ecr/pricing/): 500 MB per month of storage free for one year for private repositories, $0.10 per GB storage, $0.09 per GB egress | ~$0 (3 x 200MiB images, ~1 pull/day) | [Stringent lifecycle policy, cut image size aggressively](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Fargate | [Variable](https://aws.amazon.com/fargate/pricing/): $0.04656 per vCPU per hour, $0.00511 per GB RAM per hour (Linux x86) | $10 (0.25 vCPU, 512 GB RAM, 1 always running instance) | [Use spot instances, scale based on traffic and time of day, use Arm Linux](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Application Load Balancer | [Variable](https://aws.amazon.com/elasticloadbalancing/pricing/): $0.02646 per Application Load Balancer-hour, $0.0084 per LCU-hour, $0.0059 per hour per Trust Store Associated with Application Load Balancer when using Mutual TLS | $25 (base + unknown traffic volume) | [Migrate to Lambda](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Secrets Manager | [Variable](https://aws.amazon.com/secrets-manager/pricing/): $0.40 per secret per month, $0.05 per 10,000 API calls | $1 (2 secrets, ~100 API calls) | [All secrets in one JSON, purge development secrets immediately when PR is closed](https://github.com/szeyoong-low/canary/wiki/Defending-against-common-vulnerabilities) |
| AWS | Relational Database Service | [Variable](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3): $0.018/hour provisioned (db.t4g.micro), $0.133 per GB-month, min. 20 GiB (General Purpose SSD (gp3)), free I/O below 3,000 IOPS and 125 MB/s throughput, free backups up to 100% of provisioned capacity | $15 (1 always running instance, 20GiB storage, 1 backup) | [Single-AZ deployment, scale down at night, store user-generated data in database instead of object stores](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database) |
| AWS | CloudWatch | [Free tier](https://aws.amazon.com/cloudwatch/pricing/) | $0 | - |
| Okta | Auth0 | [Free tier](https://auth0.com/pricing) | $0 | - |
| OpenRouter | qwen3-235b-a22b-2507:exacto | [Variable](https://openrouter.ai/qwen/qwen3-235b-a22b-2507): $0.0875 / $0.35 per 1M | $5 (guess) | KV caching of tools and system prompt |
| Financial Modelling Prep | API access | [Monthly subscription (Basic)](https://site.financialmodelingprep.com/developer/docs/pricing) | $29 | $19 for an annual plan |
| Claude | Coding agent | [Monthly subscription (Pro)](https://claude.com/pricing) | $20 | $17 for an annual plan, or switch to [Cursor](https://cursor.com/pricing) (same price montly, $16 monthly) or [OpenCode](https://opencode.ai/) |
| **Total** | | | **$105** | |

Add to that the annual cost of registering the domain with NameCheap for $6.18.

> Note: I forgot to include the cost of public IPv4 addresses.
> TODO: compare this with the actual bills. The estimated total is accurate, but I have yet to examine the breakdown by service.

Offset against $200 of AWS credits.

I'm paying for this with my internship allowance and prize money from my first-year awards.

I know this is expensive (dollar-wise and time-wise - I spent more time managing infrastructure than shipping features), but I have no regrets. Everyone pays for experiences: a nice meal, a holiday, a theatre ticket. I paid for the privilege of using the same infrastructure that the biggest companies building the most important products out there use.

I [shut down](https://github.com/szeyoong-low/canary/wiki/Deprecation) the backend and database after the summer internship application season is over (which turned out to be in November, right before falling off the cost cliff), otherwise I can't justify the expenditures of this project that doesn't generate revenue.

> TODO: need to check egress fees for VPC, public IP addresses. The nice thing about using Terraform is that an AI agent can help me debug and surface hidden billable items

## Final amount paid: ~$150
- FMP: 5 x $29
- AWS: 0 (all offset by credits)
- OpenRouter: negligible
- NameCheap: $6

## Proactive monitoring
I set a [\$60 budget](https://stackoverflow.com/questions/67680601/whats-the-difference-between-alarm-budget-and-cloudwatch-alarms-billing) in the Billing and Cost Management console to provide me with alerts when actual or forecasted costs exceed it.

To ensure I'm on top of things as I experiment with various services, I also set up a [\$10 billing alert](https://aws.amazon.com/blogs/mt/setting-up-an-amazon-cloudwatch-billing-alarm-to-proactively-monitor-estimated-charges/) to my email using CloudWatch and Simple Notification Service.

> TODO: These numbers are to be adjusted based on actual usage. I may merge the two by customising the budget configuration down the line.

## Renewals
- Claude: every 15th day of the month
- FMP: every 7th day of the month
- AWS: every 2nd day of the month
- NameCheap: 29th June
- OpenRouter: Pay-as-you-go