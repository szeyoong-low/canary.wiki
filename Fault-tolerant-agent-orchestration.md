Read about tool calling:
- [Convert terminal functionality into agent tools](https://github.com/szeyoong-low/canary/wiki/convert-terminal-functionality-into-agent-tools)
- [Open-source models call tools](https://github.com/szeyoong-low/canary/wiki/Open-source-models-call-tools)

## Decision
- Use LangGraph to orchestrate the agent workflow

## Context
[Open source models call tools](https://github.com/szeyoong-low/canary/wiki/Open-source-models-call-tools) outlines how an AI agent should be the interface that users interact with.

## Using LangGraph
LangGraph is a framework for building stateful, multi-step AI workflows where each node is either an LLM call or a tool call, and edges define the control flow between them. Each step yields an intermediate result the orchestrator passes on. If any step fails (e.g. user error, model hallucination), the graph can retry or ask the user for clarification.

### Alternative considered: LangChain
While LangGraph is not needed for the MVP's linear flow, setting up its infrastructure upfront affords better scalability.

- It allows more nodes and complex logic to be added (e.g. conditionally move to insight node, seek clarification from the user or reprompt if errors occur, reprompt if there are no suitable tools). This is more a deterministic workflow than an simple autonomous [ReAct loop](https://www.mindstudio.ai/blog/what-is-react-loop-ai-agent-reasoning).

- It makes it possible for state to be persisted across prompts (e.g. across multiple chart generations in a report), so a loop is introduced.

## Graph nodes
```mermaid
flowchart LR
    user["User"]
    planning["Planning node (LLM)"]
    tool["Tool node (Python function)"]
    insight["Insight node (LLM) - WIP"]

    user == "Question" ==> planning
         == "Tool call" ==> tool
         -. "Output (TBD)" .-> insight
         -. "Text stream (TBD)" .-> user

    planning -- "Clarification/Retry" --> user
    tool -- "Clarification/Retry" --> planning
    tool == "Chart config" ==> user
```

- **Planning node:** LLM parses query and picks a tool from a given list and generates a tool call (tool name and a JSON specifying arguments to it) according to the tool's description and schema

- **Tool node:** Executes the requested tools to output a JSON chart config, combining outputs from multiple requests if necessary

- **Insight node (later):** LLM streams a brief insight about the data over SSE

By using `init_chat_model` to call models with OpenAI compatible schemas, swapping models will not involve any breaking changes.

## Retry policy
LangGraph has a built-in node-level `RetryPolicy`. It is a bad option as it re-runs the same node with the same input. "Insanity is doing the same thing over and over again and expecting different results". Recoverable errors are more of a concern than transient ones like network issues and overloaded servers. A conditional edge is the right answer.

```mermaid
flowchart LR
    P["Planning"]
    T["Tools"]
    U["Back to user"]

    P -- tools_condition --> T
    P -- no tool call --> U
    T -- success --> U
    T -- recoverable & one strike left --> P
    T -- fatal / no more strikes --> U
```

### Recoverable - get model to retry once
- DataProcessingError
- ValidationError
- More than one tool was called

Append the errors to the prompt so that the model can adjust accordingly.

### Fatal - get user to reprompt
- ImplementationError
- Model refused to call tool

### Error messages returned to the frontend
Just say that "there were difficulties processing your request, please try again". The same prompt will already be waiting for them in the text area as it is uncontrolled.

The only exception is when the model refuses to call a tool. We return the model's explanation.

All should return 422 except for `ImplementationError`, which returns 500.

## Additional information and sources
- [Function Calling - Qwen](https://qwen.readthedocs.io/en/latest/framework/function_call.html)
- [LangChain vs LangGraph: A Tale of Two Frameworks](https://www.youtube.com/watch?v=qAF1NjEVHhY)
- [Frameworks, runtimes, and harnesses](https://docs.langchain.com/oss/python/concepts/products)