## Decision
- Use LangGraph to orchestrate agents

## Context
[Open source models call tools](https://github.com/szeyoong-low/canary/wiki/Open-source-models-call-tools) outlines how an AI agent should be the interface that users interact with.

## Reasoning & consequences
LangGraph is a framework for building stateful, multi-step AI workflows where each node is either an LLM call or a tool call, and edges define the control flow between them. Each step yields an intermediate result the orchestrator passes on. If any step fails (e.g. user error, model hallucination), the graph can retry or ask the user for clarification.

```mermaid
flowchart LR
    user["User"]
    planning["Planning node (LLM)"]
    tool["Tool node (Python function)"]
    insight["Insight node (LLM)"]

    user == "Question" ==> planning
         == "Tool call" ==> tool
         -- "Chart image" --> insight
         -- "Text" --> user

    planning -. "Clarification/Retry" .-> user
    tool -. "Clarification/Retry" .-> planning
    tool == "Chart config" ==> user
```

- **Planning node:** LLM parses query and picks a tool from a given list and generates a tool call (tool name and a JSON specifying arguments to it) according to the tool's description and schema
- **Tool node:** Executes the requested tools to output a JSON chart config, combining outputs from multiple requests if necessary
- **Insight node (later):** LLM streams a brief insight about the data over SSE

By using `init_chat_model` to call models with OpenAI compatible schemas, swapping models will not involve any breaking changes.

### Alternatives considered: LangChain
While LangGraph is not needed for the MVP's linear flow, setting up its infrastructure upfront affords better scalability.
- It allows more nodes and complex logic to be added (e.g. conditionally move to insight node, seek clarification from the user or reprompt if errors occur, reprompt if there are no suitable tools). This is more a deterministic workflow than an simple autonomous [ReAct loop](https://www.mindstudio.ai/blog/what-is-react-loop-ai-agent-reasoning).
- It makes it possible for state to be persisted across prompts (e.g. across multiple chart generations in a report), so a loop is introduced.

## Additional information and sources
- [Function Calling - Qwen](https://qwen.readthedocs.io/en/latest/framework/function_call.html)
- [LangChain vs LangGraph: A Tale of Two Frameworks](https://www.youtube.com/watch?v=qAF1NjEVHhY)
- [Frameworks, runtimes, and harnesses](https://docs.langchain.com/oss/python/concepts/products)