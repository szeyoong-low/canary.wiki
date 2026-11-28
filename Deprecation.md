## Decision to deprecate Canary
Canary is my brainchild and by far the proudest and hardest thing I've ever built. Unfortunately, I must retire it.

I took the path less taken of hosting it on [self-provisioned resources](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform). This turned out to be way more [expensive](https://github.com/szeyoong-low/canary/wiki/Proactive-cost-management) than I expected. It was [justified](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform) as an investment in my passion, my learning, and my career. It became a source of confidence for me and turned out to be the key reason why I got my job as an infrastructure engineer. Now that it has paid off, I can no longer justify using my hard-earned money to keep this showcase alive by paying the fixed costs of services that nobody utilises.

While I intended Canary to be a platform for learning about system design and web development where I can experiment freely with new technologies, it made me realise that my true passion is not in web development or AI engineering. I want to become an expert in large-scale distributed data systems, and I'm itching to explore new frontiers - SRE, data engineering, C++, simulations - through new projects. I'm more excited than ever to parlay my gains here into my next adventure.

I also want my learning to be unconstrained by short-sighted decisions I made here. I tried to go deep into every aspect of building a production-ready web app and stressed every detail from cybersecurity to web design to devops. While this was the "big bang" learning I needed, I want to focus on building my problem solving muscles - grokking unfamiliar areas, becoming an expert in a domain, observing problems, and being creative in finding solutions. I found that the overly broad scope of this project forced me to delegate to my coding agent too often and too early, which made me more of a product/engineering manager than a builder and a thinker. I want to be the one who does the hard thinking and masters the tricky details instead of signing off on a problem statement or plan of action.

From a platform engineering perspective, it was foolish of me to host the project on my personal cloud accounts. If I ever revive Canary, I will migrate it to dedicated accounts for the project.

## How I'm mothballing the project
I want the latest commit on the main branch to continue serving as an accurate and complete reflection of my abilities. I want viewers to see the raw plumbing behind Canary in its full glory. As such, I will not make any changes to the IaC templates or migrate it to managed providers that allow me to host it for free.

The way to achieve this is pretty ugly. I deleted the resources that cost me money through the console:
- Secret manager: deleted all secrets with 7 day recovery window
- RDS: disabled deletion protection, then deleted without creating final snapshot or retaining automated backups. Since I have so few users with no important data, I will not bother with the cost of keeping the snapshots. It is important to note that user accounts are still alive and well on Auth0. It's just their data that's wiped out.
- ECR: deleted repository
- Fargate: deleted ECS service
- ALB: disabled deletion protection, deleted instance
- Internet Gateway: detached from VPC, deleted instance (just to be sure, though the charge for public IP addresses most likely comes from the load balancer)

A side benefit is that if I need to spin it up again, simply running `terraform apply` will spot the drift and recreate the deleted resources.

I also revoked all API tokens with LLM and data providers.

## Reviving Canary
If you are interested in seeing Canary in production, do let me know and I'd be happy to spin it up for you.

Alternatively, if you just want to try out Canary, feel free to spin up a local version using the steps outlined in `CONTRIBUTING.md`. You will need to bring your own FMP and OpenRouter keys.