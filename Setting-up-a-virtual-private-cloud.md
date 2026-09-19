To read about the infrastructure hosted on this VPC, visit:
- [Containerised backend server](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server)
- [Managing user generated content with a database](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database)

## Decision
- VPCs will be dedicated to a single environment
- All deployments will be limited to a single region (London)
- Multi-Availability Zone architecture, but expensive components will only be deployed in one AZ
- IP address allocation will be mirrored

## Context
- One production environment, N ephemeral development environments: [Automated Infrastructure-as-Code provisioning](https://github.com/szeyoong-low/canary/wiki/Automated-Infrastructure-as-Code-provisioning)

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

However, network topology is free but resources aren't. Expensive resources like the RDS database will only be deployed to one AZ to avoid doubling production deployment costs. This is the same reason why I shunned a [permanent staging environment](https://github.com/szeyoong-low/canary/wiki/Automated-Infrastructure-as-Code-provisioning). High availability is a simple config change later.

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

### Resource distribution
For details on how zonal resources are laid out, see [Containerised backend server](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server).