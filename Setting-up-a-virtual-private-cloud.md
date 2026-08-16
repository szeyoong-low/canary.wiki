## Decision
- One VPC will be used exclusively by the production environment and another will be shared by all other environments.

## Context
- One production environment, N ephemeral development environments: [Automated infrastructure-as-code DevOps](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps)

## Reasoning
### Two VPCs: one for production, one for all development
#### Advantages over a single shared VPC
- Development environments become structurally identical to production up to the network layer, so network-layer infrastructure changes can finally be tested before they hit production. These are high-risk changes.

- A PR workspace's terraform destroy cannot touch production networking because it doesn't know it exists.

#### Advantages over a dedicated VPC per PR
- No risk of hitting the VPC quota of 5 per region. While it's a soft limit raisable free through Service Quotas, it is an annoyance nonetheless.

- If I house my database in a private subnet, it will live in one VPC. VPC peering is needed to access it from other VPCs, which entails more complexity.

#### Disadvantages
- No per-PR network isolation. Just like with the [database](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps), it is quite unlikely that multiple PRs will change the network concurrently.

#### Revisit if
Private subnets need outbound internet, which necessitates an expensive NAT gateway (~ $36/month). This makes multiple VPCs unaffordable. For now, this is [completely unnecessary](https://github.com/szeyoong-low/canary/wiki/Infrastructure-deep-dive). Most other key networking components are free.

## Internal networking and outbound firewall
VPG and VPN
CIDR planning. Two VPCs should get non-overlapping CIDR blocks now (say 10.0.0.0/16 production, 10.1.0.0/16 development). Costs nothing today, and makes peering or a future account split possible later. Overlapping ranges are painful to fix once resources exist.
Internet gateway
NAT gateway - may not be needed (Fargate tasks in public subnets with assign_public_ip, plus VPC endpoints for ECR/S3/CloudWatch, avoids NAT entirely)
Subnets
Security group
Private networking
- Fargate tasks in public subnets with assign_public_ip, inbound restricted to the ALB's security group
- RDS in private subnets with no internet route — it needs no outbound access, so no NAT
- No interface VPC endpoints, which would cost more than the NAT they replace