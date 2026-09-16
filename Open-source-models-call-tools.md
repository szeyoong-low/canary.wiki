## Decision
- Use a managed inference server to run an open source AI model on a separately hosted GPU service
- The model calls the existing backend as native tools

## Context
I have a working FastAPI REST backend that supports two endpoints. One produces series-based charts, the other produces hierarchical charts.

The frontend client currently sends a HTTP request to this backend and receives a JSON chart configuration (which includes the dataset).

The web app is still fully deterministic and does not yet take user input (it currently displays fixed demos). I want to take questions from users and return a chart configuration that is displayed by the frontend client.

Effective cost management is an imperative for this project. I'm already paying $5/month for Railway and $29/month for Financial Modelling Prep (drops to $19 for an annual plan). Inference costs threaten to add a huge chunk to the bill of this project that does not generate revenue.

## Reasoning & consequences
### Alternative considered: Run agent on client's side
I toyed with the idea of using the backend API purely as a data fetching and processing tool. The frontend client will run the agent to parse prompts, assemble the processed data into charts, and summarise insights.

However, I realised that the backend is much better suited for this. Running a local model is impractical as very few consumer machines have the necessary computing resources for edge inference (particularly VRAM). It will be very difficult to cater to the wide range of hardware on clients' devices, and browser tooling is relatively thin.

Having the frontend as just a thin client keeps the backend portable, as per the [Backends For Frontends pattern](https://samnewman.io/patterns/architectural/bff/). If I want to move from [native platforms](https://github.com/szeyoong-low/canary/issues/15), they can be served by the same backend API.

### Use the current pipeline as a tool
As discussed in [Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline), AI should only be the orchestrator which turns prompts into parameters for the backend. All downstream operations are deterministic.

The only group of tools the model needs to call is what is currently the FastAPI path handlers, which are REST API endpoints. It does not make sense to get an agent to call the helper functions (i.e. transformations, chart serialisation) as ["ports and adapters"](https://medium.com/@alexdorand/port-and-adaptor-pattern-part-1-af267e4725d8). The current Python functions are better at orchestration as helper function dispatch is deterministic (based only on the inputs) and the pattern for each metric group is highly customised and fixed. The best role for the model is to extract "what to analyse", "how to analyse", "how to display", and any specific arguments needed.

It is clear that the backend path handlers need to be modified for tool calls without changing the existing logic. [Pivot backend away from REST](https://github.com/szeyoong-low/canary/wiki/pivot-terminal-functionality-away-from-REST) gives more details.

The schema can then be generated automatically with Pydantic and used by LangGraph. OpenAPI documentation is unnecessary. While there are conditionally required parameters that depend on the analysis function, we can be extremely clear about whether the model should provide arguments for them. This often boils down to a simple keyword extraction (e.g. "Index all the stock prices to *15 January*").

Claude suggested splitting my path handlers such that each analysis function has a dedicated function with a flat, fully-required schema. This is a poor suggestion for 2 reasons:
- It forgets that analysis functions are simply composed transformation verbs, and we want to analyse multiple metrics in the same chart.
- Anthropic's docs recommends having fewer, more capable tools to make the tool surface easier for the model to navigate.

With a model already trained for native tool calling, tedious fine tuning is probably unnecessary. [Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) and [OpenAI](https://developers.openai.com/api/docs/guides/function-calling#defining-functions) suggested a few ways to improve accuracy:

- Clean tool namespace, more detailed function descriptions and input schemas
- Include few-shot examples in the system prompt
- Generate [structured outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html)

[LangGraph agent orchestration](https://github.com/szeyoong-low/canary/wiki/LangGraph-agent-orchestration) will provide more details about how these tools are called.

Tool use is easy. Validation is hard. Prompt-level rules aren't enforceable unless there is a rigorous Pydantic layer that ensures the model emits well-formed inputs.

### Alternative considered: fully agentic ReAct loop
What I'm doing is strictly speaking [a workflow, not an agent](https://docs.langchain.com/oss/python/langgraph/workflows-agents). To be truly agentic, the LLM should be allowed to call tools in a loop based on its reasoning until a chart is produced.

This approach is unnecessary. As you can see from [Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline), we adopt a declarative approach to charting. As such, data fetches are deterministic and known immediately once we know what the metric group is and what analysis functions are needed. Likewise with the calculations. The implementation can be fully deterministic given the declarative specification.

### Alternative considered: let the model hunt for data on external APIs
It is definitely possible to get the model to first make a tool call the fetch the seed data, place it in LangGraph state, and make another tool call to process the data by specifying analysis functions, but:
- My aim is a cost-effective solution that does not require re-inventing the wheel. I expect that existing financial terminals have lots of deterministic pipelines tied to specific resources (e.g. `GP <GO>` on Bloomberg for charting equity prices). To acheive this, I want the model to plug into existing tools instead of mimicing the ReAct loops of probabilistic LLM chat bots.
- To parallelise the processing of individual entities, the agent will need to write a plan, spawn subagents to implement data fetching and transformation, and combine their outputs. This greatly increases the chance of errors unless verification models are used. In any case, token use and latency will be far higher than it is today, even for very simple charts.
- The external APIs I use have poor or even non-existent MCP tooling. For example, the MCP server of Financial Modelling Prep does not provide sample output. This means that I'll spend a lot of time writing MCP infrastructure and documentation for each endpoint supported, which partially defeats the objective of having fully general tools that can operate on data from any source.
- The supposed loss of generality is not as significant as it seems. Tools share most of their helpers, including all the logic for validating, sorting, and applying analysis functions as well as display functions.
- Even with decent MCP tooling, the model often does not know the most efficient way to fetch data. For example, instead of fetching capex-revenue ratios readily available at the "key metrics" endpoint, it tried to derive it from financial statements.
- The model might fetch a dataset incompatible with the pipeline. For instance, it might fetch long data when the pipeline expects wide data.

### Use a hosted inference server
The AI model will be hosted as a separate remote inference server (i.e. a containerised service on the cloud exposed at an API). GPU compute and memory are needed but Railway and Render are [CPU-only PaaS providers](https://feedback.render.com/features/p/gpu-instances). There are two options for this:

- **Unmanaged:** vLLM, Hugging Face Text-Generating Interface, Open WebUI, Ollama
- **Managed:** Together AI, Fireworks, Groq, Anyscale, Amazon Bedrock, etc.

Unmanaged self-hosting is intellectually exciting it allows me to explore how the model's throughput and cost-effectiveness can be optimised. It also gives me a far wider choice of models, as I can choose any open source model on Hugging Face. However, setting it up might be quite involved. To get a minimum viable product working, I will use a hosted server to get the agentic pipeline up and running. Furthermore, since the inference workload I need is very lightweight yet utilisation is quite low, total compute costs on a pay-per-use managed provider may be cheaper than on an unmanaged provider that charges for provisioning capacity.

I will start with OpenRouter as it is a mere aggregator of actual inference providers. This gives me the broadest model availability and avoids vendor lock-in early on. Once I firm up my model choice, it may be wise to select a provider that prioritises metrics I find to be most important.

### Use open source models that excel at specific tasks
All I need from the model is keyword extraction and native tool use (and possibly structured output, reasoning, and image summarisation). I don't need most of what frontier models offer (i.e. long-context reasoning, maths and coding, external tool use, multimodal input and output). Speed and cost effectiveness are more pertinent concerns. Models with around 30B parameters can do the job well ([Understanding Model Sizes and Parameters - APXML](https://apxml.com/courses/getting-started-local-llms/chapter-3-finding-selecting-local-llms/model-sizes-parameters), [How to Choose the Right LLM Size - Vlad Koval](https://medium.com/@vlad.koval/how-to-choose-the-right-llm-size-5b8f341ba0d5)).

For tool calling based on user prompts, I will go with [Qwen3 235B A22B Instruct 2507](https://openrouter.ai/qwen/qwen3-235b-a22b-2507:exacto). It is a [mixture of experts model](https://www.nvidia.com/en-us/glossary/mixture-of-experts/) that mimics the output of much bigger models and ranks well in the [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html). Qwen's models, particularly [3.7-Max and -Plus](https://llm-stats.com/leaderboards/best-ai-for-tool-calling), are competitive with the best frontier models at this. However, I will stick with open models as this offers me a wider choice of inference providers and allows for self-hosting later on. The chosen model is empirically good enough, as evidenced by its [low tool call and structured output error rates and high auto exacto scores](https://openrouter.ai/qwen/qwen3-235b-a22b-2507:exacto)

For reasoning and summarisation later, I will probably go with [Nvidia's Nemotron 3 Super](https://openrouter.ai/nvidia/nemotron-3-super-120b-a12b:free).

## Revisit if
- When the agent pipeline is up and running, I will explore self-hosted inference and other managed providers. I will also experiment with different models.
- Current models do not perform well on nested structured output is needed after [Analysis functions are specified as directed acyclic graphs](https://github.com/szeyoong-low/canary/wiki/Analysis-functions-as-directed-acyclic-graph)
- [Prompt caching](https://github.com/szeyoong-low/canary/wiki/Caching-optimisations) is not delivering savings on input tokens
- Prompt injection is a serious security concern. This is mitigated by the fact that the tools are a limited set that do not effect anything risky and their inputs are validated with Pydantic.

## Trade-offs accepted
- Network latency is incurred as the inference server is hosted separately from the backend
- Tool use accuracy may be lower than what users of frontier models are used to

### References
- [Inside vLLM: Anatomy of a High-Throughput LLM Inference System - Aleksa Gordic](https://www.aleksagordic.com/blog/vllm)
- [vLLM Architecture Overview](https://docs.vllm.ai/en/latest/design/arch_overview/)
- [Inside vLLM: Anatomy of a High-Throughput LLM Inference System](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm)
- [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/2023-06-20-vllm)