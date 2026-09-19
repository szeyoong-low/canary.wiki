Read about alternative architectures considered at [Containerised backend server](https://github.com/szeyoong-low/canary/wiki/Containerised-backend-server).

## Decision
Use FastAPI as the backend framework instead of Django.

## Context
The backend exists solely to serve JSON to a React frontend.
It needs to run an async LangGraph agent pipeline to fetch and process data.
It also needs to stream tokens to the insight panel in real time via SSE.

## Reasoning
My biggest regret with my [last project](https://github.com/szeyoong-low/diner2050) is that I barely understood how the backend worked. It was a Strapi black box that I uploaded content to via their GUI console and retrieved via API requests. It took me some time to realise that it is just a wrapper for database CRUD operations.

Python is the right language for this project because the data science ecosystem (e.g. pandas, polars) and major AI agent frameworks (e.g. LangGraph) are Python-first (though the [latter is not necessary](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform)).

Django carries templating, a form system, and an ORM, none of which are used in an API-only backend.

FastAPI is async-native (built on Starlette + asyncio), which is required for SSE streaming.
Django added async support later and it remains patchy. Streaming responses require workarounds and the ORM blocks the event loop unless wrapped in `sync_to_async`.

The Python AI/ML ecosystem (LangGraph, Anthropic SDK, pandas) is written against asyncio.

FastAPI also provides many other benefits:
- Automatic OpenAPI docs, which I found to be immensely helpful for testing endpoint design
- Automatic Pydantic input and output validation
- Dependency injection