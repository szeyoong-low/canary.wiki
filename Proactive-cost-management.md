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
| AWS | Elastic Container Registry | [Variable](https://aws.amazon.com/ecr/pricing/) | $? | [Stringent lifecycle policy, cut image size aggressively](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Fargate | [Fixed cost](https://aws.amazon.com/fargate/pricing/) | $? | [Use spot instances, scale based on traffic and time](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Application Load Balancer | [Fixed cost](https://aws.amazon.com/elasticloadbalancing/pricing/) | $? | [Migrate to Lambda](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server) |
| AWS | Secrets Manager | [Var](https://aws.amazon.com/secrets-manager/pricing/) | $? | [All secrets in one JSON, purge development secrets immediately when PR is closed](https://github.com/szeyoong-low/canary/wiki/Defending-against-common-vulnerabilities) |
| AWS | CloudWatch | [Free tier](https://aws.amazon.com/cloudwatch/pricing/) | $? | ? |
| AWS | Relational Database Service | [Var](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3) | $? | ? |
| Okta | Auth0 | [Free](https://auth0.com/pricing) | $0 | - |
| Financial Modelling Prep | API access | [Monthly subscription (Basic)](https://site.financialmodelingprep.com/developer/docs/pricing) | $29 | $19 for an annual plan |
| Claude | Coding agent | [Monthly subscription (Pro)](https://claude.com/pricing) | $20 | $17 for an annual plan, or switch to [Cursor](https://cursor.com/pricing) (same price montly, $16 monthly) or [OpenCode](https://opencode.ai/) |
| **Total** | | | **$x** | |

> TODO: need to check egress fees for VPC, public IP addresses. The nice thing about using Terraform is that an AI agent can help me debug and surface hidden billable items

## Proactive monitoring
I set a [\$20 budget](https://stackoverflow.com/questions/67680601/whats-the-difference-between-alarm-budget-and-cloudwatch-alarms-billing) in the Billing and Cost Management console to provide me with alerts when actual or forecasted costs exceed it.

To ensure I'm on top of things as I experiment with various services, I also set up a [\$10 billing alert](https://aws.amazon.com/blogs/mt/setting-up-an-amazon-cloudwatch-billing-alarm-to-proactively-monitor-estimated-charges/) to my email using CloudWatch and Simple Notification Service.

> TODO: These numbers are to be adjusted based on actual usage. I may merge the two by customising the budget configuration down the line.