## Context
This article focuses on [how I migrated infrastructure to AWS](https://github.com/szeyoong-low/canary/wiki/Deploy-full-stack-on-AWS-with-Terraform). To read about how deployment is done, see [Automated infrastructure-as-code DevOps](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps).

## Permissions - Identity and Access Management
The first thing I did is to set up [IAM users](https://medium.com/@saivaraprasadb/stop-being-a-noob-the-real-way-to-set-up-your-aws-account-without-breaking-everything-2d8ce9579c17) and get off the root user account. I created an admin account group and a developer account group, the former with `AdministratorAccess` permissions and the latter with no permissions attached. In keeping with the principle of granting the lowest privilege necessary, I will zero-base the privileges of the developer account. 

## Proactive cost management - Billing and Cost Management, CloudWatch, Simple Notification Service
I set a [\$20 budget](https://stackoverflow.com/questions/67680601/whats-the-difference-between-alarm-budget-and-cloudwatch-alarms-billing) to provide me with alerts when actual or forecasted costs exceed it. To ensure I'm on top of things as I experiment with various services, I also set up a [\$10 billing alert](https://aws.amazon.com/blogs/mt/setting-up-an-amazon-cloudwatch-billing-alarm-to-proactively-monitor-estimated-charges/) to my email.

> TODO: These numbers are to be adjusted based on actual usage. I may merge the two by customising the budget configuration down the line.

## Conventions
### Resource naming
Since AWS uses PascalCase, I will use kebab-case to distinguish defaults from custom resources.

### Tagging
- All resources will be tagged with their `function`: billing, compute, storage, observability, etc.
- Resources tied to deployments will be tagged with their `stage`: development, staging, production
- Tagging should be managed by the provider's default tags whenever possible. For a start, I will add `managed_by = "terraform"` so drifts are easily identifiable.

### Virtual private cloud and firewall
VPG and VPN
NAT gateway
Subnets
Security group
### Secret Manager

## Backend deployment - Elastic Container Repository, Elastic Container Service, Fargate
Multi-container
Load balancer

### Trade-off accepted - Fargate cold start management
[Vercel's fluid compute](https://vercel.com/blog/scale-to-one-how-fluid-solves-cold-starts)
[Taming cold starts on Fargate](https://aws.plainenglish.io/taming-cold-starts-on-aws-fargate-the-architecture-behind-sub-5-second-task-launches-622ebd73b051)

## Static content delivery
- Vite building
- S3
- CDN
- DNS

### Cloudwatch
