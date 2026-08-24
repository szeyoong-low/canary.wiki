## Decision
Bring the entire tech stack deployment onto a unified AWS platform managed with Terraform.

## Context
- My frontend is hosted on Vercel and my backend is on Railway. They have:
    - [Custom production domains](https://github.com/szeyoong-low/canary/wiki/Subdomain-for-API)
    - Git-based deployments to production for every push to `main`
    - Preview environments for every pull request (Vercel is automatic, Railway is via Actions and its CLI)
    - Consistent preview domain names (Vercel's matches a regex, Railway's is constant)
    - Automatic deployment status reporting (branch protection rules require success)
    - Web analytics and speed insights
    - Environment variable management and injection
    - No cold starts (Vercel's free scale to one, Railway's paid plan affords me a managed, scale-to-one serverless instance)
    - Scheduled health checks
    - Searchable build and runtime logs

- Railway gives me:
    - Skip builds if no code changes are found in watch files
    - Private networking
    - 1 instance with 8 vCPU, 8 GB

- Vercel gives me:
    - Native support for Vite
    - Instant rollback
    - CDN caching
    - Build on machine with 4 vCPU and 8 GB memory
    - Firewall and DDoS protection
    - Bundling of static assets

- Backend containerisation is done via config-as-code. I've been successful in creating a backup deployment on Render.

- I plan to add a [database, object store](https://github.com/szeyoong-low/canary/issues/10), and [caching service](https://github.com/szeyoong-low/canary/issues/11)

- I've had the opportunity to learn about cloud services at my internship both through [courses](https://skillbuilder.aws/learn/94T2BEN85A/aws-cloud-practitioner-essentials/8D79F3AVR7) and debugging a very nasty frontend server migration.

## Reasoning
### Alternatives considered - PaaS providers
I am absolutely fed up with these guys. No more next time.

- Just a few days in, Railway went down and halted builds for their free and hobby tiers. Immediately after they pushed a fix, the credits of free tier users were wiped out. This snarled devops for two days.

- My free Railway credits expired after one month, and I was forced to move onto the Hobby tier.

- In my [previous project](https://github.com/szeyoong-low/diner2050), I used [Next.js](https://github.com/szeyoong-low/canary/wiki/Single-page-app) and [Strapi CMS](https://github.com/szeyoong-low/canary/wiki/FastAPI-as-backend-framework) to gain surreal convenience at the (fatal) cost of vendor lock-in and diminished learning value. Out of nowhere, Strapi announced that free cloud plans will be discontinued and scheduled my project for deletion. I already had a terrible experience with Strapi Cloud as they hit me with really bad cold starts.

- At my internship, we used a low-code platform to save work on the frontend. The irony is that it made the little code we had to work with a living hell. The container setup instructions were skimpy, build tests failed even though I followed the tutorial, broken components were fixed by just deleting and re-adding them, and large amounts of content will overwhelm the frontend client. To cap things off, we had to paste UI code (raw HTML, CSS, JS, and SQL!) into the console without a version control-based workflow.

- When I was learning Next.js, a [tutorial](https://www.youtube.com/watch?v=L5CsIkO5xv4&t=10209s) recommended [StackAuth](https://news.ycombinator.com/item?id=41092942). In the few months since the video was published, StackAuth was no more.

I'd considered using Upstash for caching, Clerk/Auth.js/BetterAuth for IAM, and Supabase/Neon for the database. I've had good experiences with some of them, but my experiences suggest that relying on flashy convenience merchants for reliability is just not sustainable.

### Dexterity with technologies
In [Food-4BigTots](https://github.com/szeyoong-low/Food-4BigTots), my biggest regret besides the crappy tech stack is my embarassing deployment setup. I thought hosting is just a simple last leg of a project. This cannot be further from the truth. It's why there are so many DevOps/platform/infrastructure/cloud engineers around. I ended up with little separation between the front and back end and a local sqlite database, and I chose the escape hatch of PythonAnywhere. This is a glorified localhost - a server I rented to dump my code into. It ended up becoming a nightmare to maintain and I never shipped features after launch.

I realised from my experiences that my dependence on particular tools and vendors is a reflection of my general discomfort with web technologies and poor grasp of the first principles behind them. I just put things together and hoped that they will work their magic. Convenience is more like a crutch. Through this project, I've already broken through many of these abstraction layers, including by not using frontend meta-frameworks and containerising the backend myself. It's time for the big [Ah Boys to Men](https://www.imdb.com/title/tt2525596/) moment in my developer journey.

### Practice, don't just read about it
Instead of grinding Leetcode, I've applied my knowledge of data structures and algorithms and programming language design to build the lifecycle of analysis functions. In the same vein, instead of swallowing a [system design textbook](https://bytes.usc.edu/~saty/courses/docs/data/SystemDesignInterview.pdf), I want to leverage my project as a platform to practice designing good systems and making tradeoffs.

### Swing for the fences
I realised that there are three things that separate the best developers from good ones:
1. Product savvy: know how to tease out customer pains, use the right technology to meet their needs, and know how to navigate the associated trade-offs. A [heat-seeking missile for pain](https://outlierspath.com/2025/04/08/heat-seeking-missile-for-pain/).
2. Ambition: incredible code velocity, a knack for tackling insanely hard, novel, complex problems, and ready to push the boundaries of the cutting edge
3. Fully in command of their work: able to build unquestionably accurate, highly available and fault tolerant, secure, cost effective, performant, scalable, and maintainable production systems. Hacking something together is easy, making things that lasts is hard.

To achieve the third, I need to reclaim my control over infrastructure and managing low-level details like networking.

### Control over network security
With all services housed within a [Virtual Private Cloud](https://github.com/szeyoong-low/canary/wiki/Setting-up-a-virtual-private-cloud), sensitive resources like storage and databases no longer need to be exposed to the internet.

## Changes needed
### Migration to AWS
When I started using AWS at my internship, I was surprised by how comprehensive AWS's solutions are. There is a service for every need I have, and I can depend on enterprise-grade reliability instead of some hotshot PaaS provider that "moves fast and breaks things".

I will migrate the project before building out the frontend user experience as delaying this will incur technical debt once more services are added.

### Use Cloudflare
But to make sure that I'm not trading multiple vendor lock-ins for a big one, I will use Cloudflare's CDN, network proxy, and DNS (instead of CloudFront, Route 53, and Global Accelerator). They really excel at this, and I want to use the best tools for each job.

### Infrastructure-as-Code with Terraform
To make this possible, I will specify my infrastructure in a provider-agnostic way. Terraform is the industry-standard solution.

From my experience, using the console and CLI is like using a credit card. It is easy to rack up lots of debt with no clue how it came about. Stack drifts, unversioned changes, and misconfigured infrastructure are just some of the long-term pains that it causes.

Using IaC also makes it possible to give AI coding agents context about my infrastructure. This, along with version control, will greatly speed up debugging infrastructure issues, which from my experience is extremely time-consuming. (Not to mention it will be so helpful for humans making sense of the spaghetti bowl of cloud services used.)

As a bonus, IaC ensures that my staging and production infrastructure are in sync.

### Alternatives considered - AWS CloudFormation
My company uses CloudFormation stacks. However, my colleagues told me that this makes it difficult to take advantage of better pricing elsewhere. For example, GCP offers more competitive pricing on Kubernetes deployments and servers. To leave the door open, I will stay away from vendor-specific tools.

### Alternatives considered - Pulumi
Let's just say I would dread having even more Python in my codebase. I will, in due time, compile a list of my gripes with Python and TypeScript.

### Alternatives considered - bringing more services onto AWS
- I could run inference on Bedrock, but I would rather take advantage of whichever provider gives me the best deal.

- Honestly, LangGraph doesn't give me a whole lot besides a convenient interface. The graph's nodes can be built using AWS Lambda functions and assembled as a Step Function (there would be minimal code differences!). I also don't need a FastAPI app, API Gateway will do. But this will require a major pivot away from a single containerised backend app.

### Proactive cost management - Billing and Cost Management, CloudWatch, Simple Notification Service
I set a [\$20 budget](https://stackoverflow.com/questions/67680601/whats-the-difference-between-alarm-budget-and-cloudwatch-alarms-billing) to provide me with alerts when actual or forecasted costs exceed it. To ensure I'm on top of things as I experiment with various services, I also set up a [\$10 billing alert](https://aws.amazon.com/blogs/mt/setting-up-an-amazon-cloudwatch-billing-alarm-to-proactively-monitor-estimated-charges/) to my email.

> TODO: These numbers are to be adjusted based on actual usage. I may merge the two by customising the budget configuration down the line.

### Resource naming conventions
Since AWS uses PascalCase, I will use kebab-case to distinguish defaults from custom resources.

### Tagging
- All resources will be tagged with their `function`: access-control, billing, compute, storage, logging, infrastructure-as-code.

- Resources tied to deployments will be tagged with their `environment`: development (PR tagged separately), production, global, account

- Tagging should be managed by the provider's default tags whenever applicable. For a start, I will add `managed_via = "terraform"` so drifts are easily identifiable. (Console-managed resources are tagged with `console`)

This gives me full visibility of all resources using the Resource Groups & Tag Editor and enables [Attribute-based access control](https://github.com/szeyoong-low/canary/wiki/Automated-infrastructure-as-code-DevOps).