## Decisions
- Use formatted logs to capture backend state meticulously
- Retain logs in CloudWatch

## Logging is non-negotiable
When I did [CS50](https://pll.harvard.edu/course/cs50-introduction-computer-science) as a complete beginner, I remember Prof. Malan saying that using a debugger is superior to `printf` debugging. Boy oh boy, could this be further from the truth.

- When doing debugging C for the [bomb lab](https://byu-cpe.github.io/ecen224/programming-assignments/bomb-lab/#), the GNU debugger sometimes brought me to the indecipherable disassembly for standard library functions.
- Worse still, some programs might not be compiled with debug information, not to mention optimisations that make code unrecognisable.
- When doing concurrent programming in Kotlin, using a debugger was pretty hard as I needed to jump between threads to catch errors affecting the shared resource.
- When doing [GPU programming](https://github.com/szeyoong-low/3D-Cellular-Automata) for my first year group project, there was absolutely no way I could have used a debugger (there were thousands of threads!). I used a far superior debugging technique: eyeballing.
- When I was tasked with debugging programs running in the cloud during my internship, I could not have used a debugger as there are deployment-specific errors and edge cases that are triggered by real-world data.
- [Primeagen](https://open.spotify.com/episode/4dKLxxJtrftVZvMqr15IQY?si=33435b3071764c2c) recalled that `printf` debugging was the only way he could have debugged complex programs at Netflix.
- In this project, some errors are unreproducible due to external resources (API calls) and probabilistic LLMs.

`printf` should not be a taboo. In fact, it is critical for maintainability. I will intercept user prompts, LLM responses and tool calls, and external API response statuses. The first of these serves a security purpose too as it captures evidence of prompt injection attacks. Later on, database CRUD operations and resource access should be logged for the same reason.

These logs should be formatted and tagged systematically so that they can be queried efficiently. A library should serve as a wrapper for `printf`s.

## Retain logs in CloudWatch
`printf` is good for one-off heroics, but to investigate deployment issues systematically, I need to store the audit trails they provide. CloudWatch has many benefits:

- Easy querying
- Cost effective
- Native integration with many AWS applications

I will manage log groups through Terraform rather than through ECS task definitions, otherwise there is no retention policy on them. Logs will bill forever and nothing removes them on teardown.

Ingestion dominates the bill.

### Alternative considered: S3

### Alternative considered: Database
[Cost effectiveness](https://aws.amazon.com/cloudwatch/pricing/)
[text](https://aws.amazon.com/rds/postgresql/pricing/)

## Performance logging
- Container cold starts
- Data fetch times, data processing times, transit times
- Token costs, TTFT
[CloudWatch Container Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ContainerInsights.html)