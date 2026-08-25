## Decision
- VPCs will be dedicated to a single environment
- All deployments will be limited to a single region (London)
- Multi-Availability Zone architecture, but expensive components will only be deployed in one AZ
- IP address allocation will be mirrored

## Context
- One production environment, N ephemeral development environments: [Automated infrastructure-as-code DevOps](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps)

## Reasoning
### Dedicated VPCs: one for production, one for each PR
#### Advantages over a single shared VPC or a shared VPC for all PRs
- Development environments become structurally identical to production including the network layer, so network-layer infrastructure changes can finally be tested before they hit production. These are high-risk changes.

- There is network isolation between PRs, which means that there are no shared-fate concerns.

- A PR workspace's terraform destroy cannot touch production networking because it doesn't know it exists.

#### Disadvantages
- Risk of hitting the VPC/IGW/EIP quota of 5 per region. It's a soft limit raisable for free through Service Quotas. The default VPC was deleted through the console to free up one spot

- If private subnets need outbound internet, which necessitates an expensive NAT gateway (~ $36/month), this arrangement will be unaffordable. For now, this is completely unnecessary. Most other key networking components are free.

### Single region deployment
Even though I'm developing this project in Malaysia (ap-southeast-5), I will only deploy it to the London region (eu-west-2). I would love to do a cross-region migration, but I suspect I won't have time to do this after I move back for the new academic year. Also, many services are unavailable in Malaysia. For example, only a handful of models are supported on Bedrock.

As such, I will not consider multi-region deployments.

### High availability within budget
I will set up subnets in two Availability Zones in the interest of high availability (and because Application Load Balancers on AWS require enabling at least two AZs). As far as possible, I will build in robust fault tolerance.

However, network topology is free but resources aren't. Expensive resources like the RDS database will only be deployed to one AZ to avoid doubling production deployment costs. This is the same reason why I shunned a [permanent staging environment](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps). High availability is a simple config change later.

### Subnets and IP allocation
Each availability zone will have:

- One Public Subnet with public Internet connection. This will hold the frontend assets and backend servers, which users will request using HTTPS.

- One Private Subnet with no public Internet connection. This will hold the database and object stores.

So 4 subnets in total.

- For simpliciy and since my network is small, I will stick to IPv4.

- All VPCs will get CIDR block `10.0.0.0/16` and IP address allocation will be mirrored. Giving them overlapping CIDR blocks helps keep the network configurations in sync. This is acceptable: since the VPCs are for different environments, we will never peer them and a future account split is simple.

- Subnets will use blocks of size 20. This gives me [16 subnets and 4091 hosts per subnet](https://medium.com/@bigzaad1/understanding-cidr-blocks-in-aws-cloud-networking-31a3bd9578b8), which is more than enough. (Note that 5 IP addresses are reserved by AWS)

| Tier | AZ a | AZ b |
|---|---|---|
| Public | 10.0.0.0/20 (n=0) | 10.0.16.0/20 (n=1) |
| Private | 10.0.128.0/20 (n=8) | 10.0.144.0/20 (n=9) |

- Splitting at subnet portion of the IP range at the halfway mark gives a nice property: the 17th bit is the private subnet flag. Looking at the IP address instantly tells us whether it is public or private. It also gives us all private subnets in one CIDR (10.0.128.0/17) via route summarisation. An added benefit is that adding a new pair of subnets is easy as it is just like adding houses on opposite sides of a street.

### Networking
Route table

- Internet Gateway provides routing target for default IP and performs 1:1 NAT between private and public IP (fully managed)

> Fargate tasks in public subnets with assign_public_ip, inbound restricted to the ALB's security group only isolation is the security group — one misconfigured ingress rule and the task is on the open internet, with no second layer behind it. Also note why you need the public IP at all: Fargate must reach ECR, Secrets Manager and CloudWatch Logs to even start a task. The alternative (private subnets + interface VPC endpoints) is ~$7/month per endpoint per AZ, so you'd pay more than the NAT gateway you're avoiding.

- No NAT Gateway is needed

> Teardown will bite you. The most common terraform destroy failure in this exact topology is a VPC that won't delete because ALB or Fargate ENIs are still detaching — AWS releases them asynchronously, minutes after the resource is "gone." Given you're destroying VPCs on every PR close, plan for retries and explicit depends_on ordering. This is the operational risk your "guard against failed teardowns" TODO should point at.

### Outbound firewall
Security group

Egress control is a stub. Worth deciding now: security groups are stateful and default to allow-all egress, so "outbound firewall" means explicitly replacing that default rule. NACLs are stateless, subnet-level, and a common source of baffling bugs — I'd skip them entirely at this scale and say so in the doc.