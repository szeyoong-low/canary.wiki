## Decision
- Deploy backend as a Docker container on serverless infrastructure
- Use an Application Load Balancer to route traffic to instances (on-demand and spot) in multiple AZs scaled by request count per target
- Mitigate cold starts using various common techniques
- Place containers in public subnets with public IPs assigned
- Use security groups to provide a firewall for containers
- Build container images once and promote
- Provide backend development previews with URLs that correspond to those of the frontend
- Build once and promote
- Use the secret manager to provide sensitive environment variables

## Context
- I currently deploy my backend as a container on Railway. I use a Dockerfile to configure it as far as possible, but still use the console for some tasks like setting environment variables.
- CNAME records associate my custom subdomain with the Railway production domains

## Backend as a container
### How containerisation started
During the sandbox phase, I faced an issue with Railway that prevented my build from progressing. It was caused by a bug fix for a major server backlog that caused all free builds to be paused and free user credits to be set to zero. Although the issue was resolved later, I realised that I needed to minimise my dependence on the console to make my deployments more portable in case a migration is needed. I started using Dockerfiles instead of platform-specific formats the specify how my backend application should be containerised. 

### Fargate over Lambda
I seriously considered rebuilding my backend as a series of Lambda Functions to take advantage of its ability to scale-to-zero while achieving subsecond cold starts. It will also be much cheaper as it does not need a load balancer (API Gateway is [dirt cheap](https://aws.amazon.com/api-gateway/pricing/)). My backend is currently stateless and I plan to store user data in databases and object stores. During the development phase, traffic will be spiky, which Lambda's pricing rewards. Users will [generate charts in a report](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) and retry when the results are not what they expect, but this doesn't require a stateful session with the backend as it just involves appending to the conversation thread, dumping it into an in-memory cache and sending it back to the inference provider on each turn.

- This entails creating a function for each endpoint and using an API Gateway to route incoming HTTP requests. The biggest of these will be the agent endpoint, which will hold all of the existing code powering the data pipeline.

- Other smaller Lambdas handling database CRUD operations will be called by the frontend or the agent Lambda.

- I can go further to ditch Langgraph and hand roll the agent orchestration. Each node in the state graph will be a Lambda function, and a Step Function can do the orchestration.

- The least radical redesign will be running a container on Lambda. As far as I can tell, this is not a great idea as pulling container images means bad cold starts. Container support is also [limited](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html).

- A middle path will use an adapter like [Mangum](https://mangum.fastapiexpert.com/adapter/) or [Lambda Web Adapter](https://github.com/aws/aws-lambda-web-adapter) to keep my entire FastAPI code intact without running a container.

I observed that this might not be a great idea in reality.

- The agent makes numerous external API calls, including to one to an LLM. Depending on the query, the tools may fetch data from multiple external endpoints. If I give the agent web search capabilities, this will become a ReAct loop. It may even make multiple custom tool calls. API Gateways close connections after 30 seconds, so it is unsuitable for my long and unpredictable workloads (I believe a reasonable estimate of where P99 response times will be is ~60 seconds). This is no longer a hard limit as AWS now allows customers to [raise their limits](https://aws.amazon.com/about-aws/whats-new/2024/06/amazon-api-gateway-integration-timeout-limit-29-seconds/).

    - Note that streaming summaries over SSE is not in itself a problem as API Gateway [has started supporting this natively for REST APIs](https://medium.com/@johannesfloriangeiger/server-sent-events-with-aws-lambda-response-streaming-c460b0944c89). The issue is that we don't know when we will start streaming. I could use a [Lambda URL](https://docs.aws.amazon.com/lambda/latest/dg/configuration-response-streaming.html) to get round the API Gateway if I use the adapter.

- While this is a solo project, I want to approach it as I would a full-scale one. If lots of junior analysts and consultants depend on my app, traffic will be consistent throughout office hours (though let's be real, traffic will continue into the wee hours of the morning). I want to learn architectures that work in industry, not just for hobby projects.

- Lambda bills wall-clock but my backend spends most of its life idle waiting on the LLM and the external API. Fargate can handle hundreds of concurrent I/O-bound requests in one task.

- My package includes huge Python libraries including Langchain and Polars. This pushes lambda cold starts to the upper end, while an always-running Fargate task is always warm. Lambda cold starts can reach several seconds if [run in a VPC](https://medium.com/@repobaby/fargate-vs-lambda-an-easy-guide-to-choosing-the-right-kind-of-serverless-82d45457e35f). It is simply untrue that Lambda layers don't contribute to cold starts. Just as with image pulling, content needs to be fetched from an S3 bucket, unzipped, and mounted at the `opt/` directory.

- If cold starts hurt, then the Lambda-per-endpoint approach is unworkable, not to mention the hand-rolled orchestrator. Each Lambda call will involve network latency and cold starts. [Provisioned concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html) and [managed instances](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html) are options.

- Note: Lambda instances [can reuse database connections](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html), so this is not a disadvantage.

The most pragmatic reason is that I already have a working container image that ran on Render and Railway. Lambda deployment is also a lot messier as dependencies need to be bundled together or zipped separately into a Lambda. Code and dependencies will need to be stored to an S3 bucket, which runs into the same complexity as the frontend (I managed to sidestep this by using the abstraction provided by Cloudflare Workers). Nonetheless, I will revisit this decision once the app is fully built out as using Fargate is very costly (see below).

### [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html) as reverse proxy
While this is an idiomatic pattern, it's worth explaining why this is used over close alternatives. What I need is simply a path to route HTTPS requests (OSI level 7), so it makes sense to use an [Application Load Balancer](https://medium.com/@xiaotiancheng.orange/comparison-between-alb-nlb-and-glb-4444f3291173). A load balancer is needed to distribute traffic evenly among multiple Fargate instances, which an API Gateway [does not provide](https://www.ibm.com/think/topics/api-gateway-vs-load-balancer). I don't need most of what API Gateways provide, which includes route routing and authentication, as these are covered by my app. A nice side effect is that regular health checks come for free.

ALBs are [expensive](https://aws.amazon.com/elasticloadbalancing/pricing/). If each environment gets its own ALB at ~$20/month, I will spend $40-60/month on a single component. For now, I will accept this as the price of removing uncertainty, but I will revisit this once my app is fully built up. Infrastructure discipline is extremely important, so PRs should only be opened when serious work is being done.

### Elastic Container Service clusters and spot instances
My biggest misconception of Fargate was that it scales to zero like the PaaS providers I'm used to. Fargate is best understood as a managed EC2 instance that runs containers. Scaling is your own business.

> TODO: Will do later

Since my backend is relatively interruption-tolerant (since I'm expecting a ~60s P99, it can respond within two minutes before forced shutdown in all but extremely rare cases), I will run tasks on Fargate spot to take advantage of a [70% discount](https://aws.amazon.com/fargate/pricing/). Nonetheless, the base load must be held on an on-demand instance otherwise there will be periods of zero capacity during a reclaim.

AWS makes this safer by [deregistering targets from the ALB target group](https://www.amazonaws.cn/en/new/2023/amazon-elastic-container-service-improves-accuracy-of-service-load-balancing/) before issuing a SIGTERM message to the Spot task so that no new traffic is sent to the instance being shut down. [`stopTimeout` and deregistration delay](https://repost.aws/knowledge-center/fargate-spot-termination-notice) for the task should be less than two minutes. (Don't confuse the ALB with the ECS task.) Exec form must be used over shell form for `CMD`, as `sh` is PID 1 and uvicorn never sees SIGTERM.

Inefficient resource allocation is poor cost discipline as Fargate bills per second based on vCPU and memory reserved, not consumed. However, auto-scaling based on compute capacity utilised is a poor metric as my container is an asynchronous service that spends most of its time awaiting responses from external APIs. CPU usage can be low while the instance is saturated with concurrent in-flight requests. I will scale and route traffic based on the request count per target.

As discussed, I aim to always have a container running to avoid cold starts since I'm planning for steady traffic. However, I will scale to zero during the wee hours of the morning. I with set a minimum task count of one and a maximum of two for peak hours, and zero and one respectively during off-peak hours and for development. This is more targeted than setting predictive scaling based on time. If there is more than one task, they should be split evenly between the two subnets in different Availability Zones.

As for the vCPU and memory, I will start with the lowest configuration possible (.25vCPU/512MiB) and crank up if performance is inadequate. This is a far cry from what I got with Railway (8vCPU/8GB), but I don't see any difference in performance (if anything, it feels faster now).

### Cold start mitigation
> TODO

Accordingly, cold starts aren't a major concern, though I will pick the following [tried-and-tested](https://aws.plainenglish.io/taming-cold-starts-on-aws-fargate-the-architecture-behind-sub-5-second-task-launches-622ebd73b051) low-hanging fruits:

- Load container images lazily by indexing with Seekable OCI (which can halve cold start times)
- [Aggressively cut image size](https://oneuptime.com/blog/post/2026-02-08-how-to-reduce-docker-image-size-for-python-applications/view)
    - I already use the slimmed Python base image and don't download dev dependencies, but the image size stands at 1.14GB
    - Flatten the number of layers, use multi-stage builds
    - `.dockerignore`
    - Evade caches
    - [Shell vs exec forms](https://emmer.dev/blog/docker-shell-vs.-exec-form/)

I will hold off on the fun until I've added proper performance logging.

## Networking
### Place in public subnets
Since my container gets requests over the public Internet and fetches data over the same, it is a no brainer to place it in public subnets. A sweet consequence is that I avoid having an [expensive Network Address Translation Gateway](https://aws.amazon.com/vpc/pricing/), which will complete my [gang of four](https://en.wikipedia.org/wiki/Gang_of_Four) along with Fargate, ALB, and RDS.

Public IPs will be assigned to the Fargate instances as they must reach regional resources outside the VPC like ECR, Secrets Manager, and CloudWatch Logs. The alternative is extremely pricey [interface VPC endpoints](https://aws.amazon.com/privatelink/pricing/).

### Route tables
The [Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html#vpc-igw-internet-access) provides routing target for the default IP address and performs 1:1 NAT between private and public IP. For now, all traffic is between the backend containers and the public Internet, so no other [route table entries](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-route-tables.html) are needed.

### Security groups as firewall
> TODO: allow only Cloudflare IPs

I will use [Security Groups](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) to gate access to the backend. They are stateful (will allow egress if ingress is allowed) and default to deny-all ingress and allow-all egress (since both access the public Internet).

The ALB's SG takes all 443 (HTTPS) from the Internet, while the task's SG opens 8000 only to the ALB SG. Both get allow-all egress. This makes the ALB a watertight reverse proxy for the task.

[Network Access Control Lists](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html) operate at the subnet-level, so they are unsuitable for now.

## Domain names
### Serve backend at a subdomain
I could prepend an `/api/*` path segment and use a Cloudflare Worker as a reverse proxy which streams responses to the client, but this is wholly unnecessary. Serving the API from an `api.` subdomain is much cleaner. In industry, subdomains are idiomatic (e.g. `api.stripe.com`, `api.github.com`). It bears repeating that the backend endpoints are not secrets as they must live in the browser. Nonetheless, an end user cannot inadvertently learn about my development endpoints as Workers code is server-side.

### CORS middleware
The development preview URLs are unique per pull request (e.g. `https://dev-n-canary.low-szeyoong.workers.dev`), so they cannot be enumerated in the `ALLOWED_ORIGINS` list. Instead, `CORSMiddleware` is configured with `allow_origin_regex` to match the predictable pattern, which I specified when [deploying Cloudflare workers](https://dev-\d+-canary\.low-szeyoong\.workers\.dev). The `ALLOWED_ORIGINS` variable continues to hold the explicit whitelist for `localhost:5030` (dev) and the stable production URL.

### Consistent URL format for development
In return, my frontend depends on the backend preview URLs being `dev-n-api.canary.markets`. Per-PR CNAME records are needed to associate a subdomain with an ALB. Note the hyphen: [Cloudflare's Universal SSL](https://developers.cloudflare.com/ssl/edge-certificates/universal-ssl/) only covers the apex and first-level subdomains, so a nested `dev-n.api.canary.markets` has no edge certificate and fails the TLS handshake with `ERR_SSL_VERSION_OR_CIPHER_MISMATCH` before a request is made. Deeper wildcards need [Advanced Certificate Manager](https://developers.cloudflare.com/ssl/edge-certificates/advanced-certificate-manager/), which is chargeable, so the name is flattened instead. For the same reason, I don't support `www.api.canary.markets`.

### TLS certificate
When Cloudflare [proxies traffic to an origin](https://developers.cloudflare.com/dns/proxy-status/use-cases/), it terminates TLS with the client at the edge and establishes a separate secure communication with the origin server (ALB on AWS). The origin has to present a [TLS certificate](https://www.cloudflare.com/learning/ssl/what-is-an-ssl-certificate/) Cloudflare will accept.

I will get a public certificate from AWS Certificate Manager, which is free and trusted by Cloudflare's strictest origin mode. One wildcard cert issued once in the global workspace for `*.canary.markets` as [SANs](https://support.dnsimple.com/articles/what-is-ssl-san/) avoids waiting on ACM issuance plus DNS propagation before the ALB for a new PR can come up.

## Artifact lifecycle
### Build on GitHub Actions runner
A job will build the container image using Docker Buildx. This is free-of-charge for public repos. A nice side effect is that build logs are free.

### Elastic Container Registry
Upload the immutable image to the repository housed in the global environment. Just like with the [frontend](https://github.com/szeyoong-low/canary/wiki/Edge-delivery-of-static-content), I will tag versions with the Git SHA. This gives me a constant ID to deploy and rollback to.

Enabling scanning on push gives me [basic Common Vulnerabilities and Exposures scanning](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html) for free. [Server-side encryption](https://docs.aws.amazon.com/AmazonECR/latest/userguide/encryption-at-rest.html) with AES256 is sufficient.

The lifecycle policy should not delete images that might be rolled back to. However, [ECR storage](https://aws.amazon.com/ecr/pricing/) is not free (and not exactly cheap). I will expire untagged images after a day (these are pure garbage) and keep the last three production images as the rollback window. Development branches can only have one container image in the repository at any point in time. We will prefix images belonging to development branches with `dev-n-` and purge this pattern before proceeding with uploading. A nice side effect is that pushes will be idempotent, meaning re-running the pipeline on the same commit will not lead to tag collisions that fail the job as it this is mutating an immutable image. 

Promotion to production requires adding a new tag to the image with prefix `release` and [deleting the old tag](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_BatchDeleteImage.html). The `release` prefix is necessary because we can neither [use negative patterns](https://docs.aws.amazon.com/AmazonECR/latest/userguide/lifecycle_policy_examples.html) in lifecycle policy nor drop the prefix of immutable images. Pruning of development images is exclusively the job of the CI/CD pipeline.

### Task definition
The ECS task definition managed through Terraform should take a variable that is the Git commit SHA. This is the tag of the image to be pulled from the repository.

There is already a concurrency group guarding the production deployment workflow.

### Deployment status checks
> TODO: Currently not done due to Cloudflare's Bot Fight mode blocking GitHub Actions runners

For development environments, add a health check as a new job. Just check that a `status=200` is returned when curling `/health` through the development URL.

For production, replace the automatic Railway deployment workflow with a new GitHub Action to do the same thing.

Ongoing health checks are provided by the load balancer. [Don't confuse](https://www.reddit.com/r/aws/comments/lnmm2e/does_anyone_have_a_good_explanation_of_how_the/) the load balancer's check (which only decides where to route) with the ECS task definition's (notice a wedged task and replace it even after the load balancer has stopped sending it traffic). Note that the image [must have its own healthcheck](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html).

### Instant rollback
> TODO

Just point the service to a prior task definition revision by enabling the ECS deployment circuit breaker with rollback and making sure the ECR lifecycle policy can't expire the image.

## Teardown hazard
The most common terraform destroy failure in this exact topology is a VPC that won't delete because ALB or Fargate ENIs are still detaching. AWS releases them asynchronously, minutes after the resource is "gone". When Terraform destroys the subnets and security groups it gets a DependencyViolation because an ENI still references them.

I will allow for multiple retries and use Hashicorp's time provider to wedge a delay in between.

## Revisit if
- Measure the P99 response time. This will determine whether Fargate spot is defensible.

## References
- [AWS Fargate or AWS Lambda?](https://docs.aws.amazon.com/decision-guides/latest/decision-guides/fargate-or-lambda.html)
- [Fargate vs. Lambda: An Easy Guide to Choosing the Right Kind of “Serverless”](https://medium.com/@repobaby/fargate-vs-lambda-an-easy-guide-to-choosing-the-right-kind-of-serverless-82d45457e35f)
- [Vercel's fluid compute](https://vercel.com/blog/scale-to-one-how-fluid-solves-cold-starts)
- [What is TCP/IP?](https://www.cloudflare.com/learning/ddos/glossary/tcp-ip/)
- [What is asymmetric encryption?](https://www.cloudflare.com/learning/ssl/what-is-asymmetric-encryption/)
- [What is BGP? | BGP routing explained](https://www.cloudflare.com/learning/security/glossary/what-is-bgp/)
- [What happens in a TLS handshake? | SSL handshake](https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/)