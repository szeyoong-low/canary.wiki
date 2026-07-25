## Decision
- Use a hosted inference server to run an open source AI model on a separate GPU service
- The model calls the existing backend as a native tool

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
As discussed in [Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline), AI should only be the orchestrator which turns prompts into parameters for the backend, which it calls as a native tool. All downstream operations are deterministic.

Create a backend endpoint that receives and uses AI to parse a prompt (a question from the user) into a tool call. The model gets the prompt and a list of tools (along with their descriptions and interfaces). The model returns a tool call (tool name and a JSON specifying arguments to it), which an orchestrator (e.g. LangGraph) executes and passes around.

### Making the existing pipeline tool-call-friendly
The only group of tools the model needs to call is what is currently the FastAPI path handlers, which are REST API endpoints. It does not make sense to get an agent to call the helper functions (i.e. transformations, chart serialisation) as ["ports and adapters"](https://medium.com/@alexdorand/port-and-adaptor-pattern-part-1-af267e4725d8). The current Python functions are better at orchestration as helper function dispatch is deterministic (based only on the inputs) and the pattern for each metric group is highly customised and fixed. The best role for the model is to extract "what to analyse", "how to analyse", "how to display", and any specific arguments needed.

It is clear that the backend path handlers need to be modified for tool calls without changing the existing logic. [Pivot backend away from REST](https://github.com/szeyoong-low/canary/wiki/Pivot-backend-away-from-REST) gives more details.

The schema can then be generated automatically with Pydantic, and LangChain/LangGraph will automatically derive tool specs from typed Python functions with docstring. OpenAPI documentation is unnecessary. While there are conditionally required parameters that depend on the analysis function, we can be extremely clear about whether the model should provide arguments for them. This often boils down to a simple keyword extraction (e.g. "Index all the stock prices to *15 January*").

Claude suggested splitting my path handlers such that each analysis function has a dedicated function with a flat, fully-required schema. This is a poor suggestion for 2 reasons:
- It forgets that analysis functions are simply composed transformation verbs, and we want to analyse multiple metrics in the same chart.
- Anthropic's docs recommends having fewer, more capable tools to make the tool surface easier for the model to navigate.

With a model already trained for native tool calling, tedious fine tuning is probably unnecessary. [Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) and [OpenAI](https://developers.openai.com/api/docs/guides/function-calling#defining-functions) suggested a few ways to improve accuracy:

1. Clean tool namespace, more detailed function descriptions and input schemas
2. Include few-shot examples in the system prompt
3. Generate [structured outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html)

### Agent orchestration
LangGraph is a framework for building stateful, multi-step AI workflows where each node is either an LLM call or a tool call (Python functions), and edges define the control flow between them. All that we need for now is a single [ReAct](https://www.mindstudio.ai/blog/what-is-react-loop-ai-agent-reasoning) iteration.

- **Planner node:** LLM parses query and fills in the parameters of an internal API request
- **Tool node:** calls the requested tools to output a JSON chart config, combining outputs from multiple requests if necessary
- **Insight node (later):** LLM streams a brief insight about the data over SSE

Each step yields an intermediate result the orchestrator passes on. If any step fails (e.g. user error, model hallucination), the graph can retry or ask the user for clarification.

While LangGraph is not neeeded for a strictly linear planner to visualiser flow, adding this infrastructure allows more complex logic (e.g. retries, clarification) and more nodes to be added.

LangGraph provides a pre-built `create_react_agent` loop, which can be replaced with a more customisable StateGraph..

### Use a hosted inference server
The AI model will be hosted as a separate remote inference server (i.e. a containerised service on the cloud exposed at an API). GPU compute and memory are needed but Railway and Render are [CPU-only PaaS](https://feedback.render.com/features/p/gpu-instances).

- **Self-hosted:** vLLM, Hugging Face Text-Generating Interface, Open WebUI, Ollama (on RunPod, Lambda Labs, CoreWeave, Fly.io)
- **Managed:** Together AI, Fireworks, Groq, Anyscale, OpenRouter, Amazon Bedrock, FriendliAI, banana.dev

Self-hosting is intellectually exciting it allows me to explore how the model's throughput and cost-effectiveness can be optimised. It also gives me a far wider choice of models, as I can choose from all models on Hugging Face. However, setting it up is quite involved. To get a minimum viable product working, I will use a hosted server to get the agentic pipeline up and running. Furthermore, since the inference workload I need is very lightweight yet utilisation is quite low, total compute costs on a pay-per-token will be cheaper than on a rented GPU which is provisioned 24/7. 

By using the OpenAI SDK to call the service at an OpenAI compatible API over HTTP, swapping models will not involve any breaking changes.

### Use open source models that excel at specific tasks
All I need from the model is keyword extraction and native tool use (and maybe reasoning + summarisation of text/an image). I don't need most of what frontier models offer (i.e. advanced reasoning, maths and coding, external tool use, multimodal input and output). Speed and cost effectiveness are more pertinent concerns. Models with around 30B parameters can do the job well.

For tool calling based on user prompts, I will go with [Qwen 3](https://openrouter.ai/qwen/qwen3-235b-a22b-2507:exacto) models.
It is also well supported on managed hosting providers.

For reasoning and summarisation later, I will probably go with [Nemotron 3 Super](https://openrouter.ai/nvidia/nemotron-3-super-120b-a12b:free).

- [Mixture of experts models](https://www.nvidia.com/en-us/glossary/mixture-of-experts/)
- [Understanding Model Sizes and Parameters - APXML](https://apxml.com/courses/getting-started-local-llms/chapter-3-finding-selecting-local-llms/model-sizes-parameters)
- [How to Choose the Right LLM Size - Vlad Koval](https://medium.com/@vlad.koval/how-to-choose-the-right-llm-size-5b8f341ba0d5)

Other candidates:
- [GPT OSS](https://console.groq.com/docs/model/openai/gpt-oss-20b)
- [Llama](https://console.groq.com/docs/model/llama-3.1-8b-instant)
- Mistral Small / Ministral
- Hermes 3
- Functionary

## Revisit if
- When the agent pipeline is up and running, I will explore self-hosted inference and other managed providers. I will also experiment with different models.
- Prompt injection is a serious security concern. This is mitigated by the fact that the tools are a limited set that do not effect anything risky and their inputs are validated with Pydantic.

## Trade-offs accepted
- Network latency is incurred as the inference server is hosted separately from the backend
- Tool use accuracy may be lower than what users of frontier models are used to

### References
- [Inside vLLM: Anatomy of a High-Throughput LLM Inference System - Aleksa Gordic](https://www.aleksagordic.com/blog/vllm)
- [vLLM Architecture Overview](https://docs.vllm.ai/en/latest/design/arch_overview/)
- [Inside vLLM: Anatomy of a High-Throughput LLM Inference System](https://vllm.ai/blog/2025-09-05-anatomy-of-vllm)
- [vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention](https://vllm.ai/blog/2023-06-20-vllm)
- [Function Calling - Qwen](https://qwen.readthedocs.io/en/latest/framework/function_call.html)
- [Berkeley Function-Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)
- [Tool Calling with Local LLMs: A Practical Evaluation](https://www.docker.com/blog/local-llm-tool-calling-a-practical-evaluation/)