Read about the existing API:
- [Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline)
- [Analysis functions as directed acyclic graph](https://github.com/szeyoong-low/canary/wiki/Analysis-functions-as-directed-acyclic-graph)

## Decision
Convert the existing backend API endpoints into plain functions that LLMs can call as tools

## Context
Backend path handlers are currently built to accept arguments as HTTP path and query parameters. All those it needs for orchestration are typed and validated by FastAPI via Pydantic, while the rest of the raw query parameters are threaded to every analysis function. Each one validates its own slice with a dedicated Pydantic model.

As explained in [Open source model calls tools](https://github.com/szeyoong-low/canary/wiki/Open-source-model-calls-tools), it is necessary to modify the path handlers that orchestrate helper functions into plain Python functions that a LLM can call as a tool.

LLMs on OpenAI-compatible APIs expects tools to be exposed in the OpenAI tool format (`[name, description, JSON schema]`).

## Reasoning and consequences
### Conversion of endpoints into tools
Besides the two FastAPI/Starlette types they use, `QueryParams` and `HTTPException`, the "path handlers" already have little coupling with the REST/HTTP transport layer. We start by abstracting out the core logic into plain Python functions that are shared by the FastAPI routes and LangGraph tool nodes.

To help with schema generation, these functions should take all arguments needed for orchestration. The ones needed by individual analysis functions will be composed into the top-level model and made optional (just for Pydantic argument schema generation, their descriptions will note when they are needed). To achieve this, composition will be done by Pydantic's `create_model` iterating over each model's `model_fields` and rebuilding as optional, instead of inheritance. Analysis functions will use their individual models for validation as per the status quo.

On top of the existing bespoke Pydantic models used by analysis functions, the top-level function will validate its arguments with a Pydantic model. Arguments will be gathered into a `dict[str, Any]` and passed around just like `QueryParams` is now. This plain dictionary can hold collections, so we just take a list where it is possible to pass in multiple values for a query parameter (no more multi-dict shenanigans). For simplicity, we assume that if two analysis functions share the same parameters, they will be passed the same arguments. This will no longer be an issue once [the specification of analysis functions as directed acyclic graphs](https://github.com/szeyoong-low/canary/issues/55) allows arguments to be scoped.

### Documentation of tool schema fields
Examples should be given whenever possible.

- System prompt: Grammar
    - What analysis functions are, how they should be composed, what is invalid

- Function docstring: Tool description
    - What this metric group is for

- Field descriptions: Vocabulary
    - Valid base metrics for this metric group, what is valid
    - Allowed values: base metrics, aggregate and individual

- Model docstrings: Conditional requirement

- Analysis function docstrings

### Custom errors
Fault tolerance is achieved by allowing the model to see errors and correct them. A malformed analysis or a model hallucination should be handed back to the model as a tool result so it can retry or ask for clarification. It should be replaced with a custom exception (e.g. `AnalysisError`) that along with Pydantic's `ValidationError` is translated at the boundary to a `HTTPException` in the API or a tool error in LangGraph to prompt a re-try. Other non-recoverable errors should be propagated all the way up.

### Deprecation of existing API
Once the agentic pipeline is ready, the path handlers will cease to be exposed as API endpoints.

- They should be tested using the unit test suite. (A backdoor will still be available in development environments for smoke testing. The endpoints will simply pass raw path and query parameters. An multi-dict to dict adapter is needed.).
- Eventually, individual charts and reports will be stored and retrieved as JSON blobs in a database. The frontend client will never call the existing path handlers directly.
- This also affords me the freedom to change how charts are specified for the orchestrators, as these are now internal implementation details.

### Revisit if
- [The specification of analysis functions as directed acyclic graphs](https://github.com/szeyoong-low/canary/issues/55) is materialised

### References
- [Tools and Function Calling - LangChain DeepWiki](https://deepwiki.com/langchain-ai/langchain/2.3-tools-and-function-calling)
- [Structured Tools](https://www.langchain.com/blog/structured-tools)