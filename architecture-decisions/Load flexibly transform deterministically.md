## Decision
The analysis that can be applied is limited to those supported by terminal, just like in real-world financial terminals where a fixed set of analysis functions can be applied to a vast pool of subjects.
- Data loading should be flexible to cover all possible subjects of analysis.
- Data transformation should be deterministic to maintain speed, reliability, and efficiency.

## Context
### Outline of backend architecture
[Pull request 26](https://github.com/szeyoong-low/canary/pull/26) gives a proof-of-concept backend pipeline.

It uses incoming HTTP requests to fetch data from an external API before manipulating it and returning a chart config.

### Planned agent orchestration
The vision is for an AI agent to handle the query lifecycle, so that free-text queries can be parsed into internal API requests.

LangGraph is a framework for building stateful, multi-step AI workflows where each node is either an LLM call or a tool call (Python functions), and edges define the control flow between them. 

- **Planner node:** LLM parses query and makes an internal API request
- **Research node:** uses tools to fetch data from external API
- **Transformer node:** uses tools to clean raw API data
- **Visualiser node:** uses tools to output JSON chart config
- **Storyteller node:** LLM streams a brief insight about the data over SSE

Each step yields an intermediate result that the orchestrator passes on.
If data fetch fails, the graph can retry or ask the user for clarification.

## Reasoning
### Lack of generality
Having each step in the pipeline as a standalone modular function provides the infrastructure for scaling to handle all kinds of requests.
This means performing any kind of analysis on any kind of metric fetched from a variety of external APIs.
This also paves the way for them to be used as tools by LangGraph nodes.

However, most of these building blocks are highly specific.
- **per metric per analysis type** (e.g. capex-revenue ratio time series benchmark) - path handler
- **per analysis type** (e.g. time series benchmark) - query model, serialise
- **per external API** (e.g. Financial Modelling Prep) - load Polars
- **per external endpoint group** (e.g. financial statement-related) - loader
- **per analysis type group** (e.g. financial statement one percentage) - transformer
- **per chart type** (e.g. line graph) - Echarts config

This means that the backend's capabilities will be limited to the supported API endpoints. It will be impossible to expand coverage to even a small fraction of human curiosity, which defeats the purpose of having an agent to parse arbitrary queries as most queries cannot be handled with the available tools.

### MCP for data fetching
MCP is a standard protocol for exposing tools and data to an LLM.

If the planner agent is equipped with an MCP client, it can use MCP servers of external APIs that expose API endpoints as tools with schemas the model can call. For example, [Financial Modelling Prep](https://site.financialmodelingprep.com/developer/docs/mcp-server) has a server. This means that the model will extract keywords and make external API requests without needing custom loaders for each endpoint group.

However, custom data transformers and output serialisers are still needed. An LLM should never perform any data manipulation, so that they are deterministic, cheap, and fast.

## Consequences
### Restructuring of backend pipeline
Tools need to be more general and composable to improve scalability.
- **Fully general** - query model
- **Per data shape (long vs wide)** - loader, transformer, merger 
- **Per analysis type** (e.g. simple time series) - path handler
- **Per router (e.g. Cartesian charts)** - serialise, Echarts config

### Changes needed
- Each specific analysis is available at its dedicated endpoint, e.g. `/simple-time-series/capex-revenue-ratio?display=line&tickers=AMZN&tickers=MSFT&start=2021-01-01&end=2025-12-31&period=annual`
- Routers group analysis types with similar data shapes *and* schemas, e.g. line/bar charts vs treemap vs sankeys
- Endpoints make no assumptions about what data they should fetch and which external API they are to use.
    - For example, the `simple-time-series` endpoint should handle all kinds of metrics e.g. capex-revenue ratio, bond yield spreads, stock price movements.
    - This can be achieved with a lookup table linking metrics with external APIs, endpoints, schemas, fields, etc. (see diagram). In the next phase, this will be replaced by the planner node equipped with an MCP client.
- Allow query models to receive any subset of a group of common parameters
    - Expand the model while setting sensible defaults and making fields optional
    - Pydantic is focused on type checking and semantic checking (start date must come before/on end date)
    - Endpoints use the lookup table to enforce that the client provided exactly the right variable arguments to be used in the loader
- Loaders should become per data shape and convert responses into Polars dataframes
- Establish two interfaces for the loaders and a per data shape transformer that takes a dictionary of parameters and a transformation recipe.
    - Wide dataframe shape (i.e. `[index, <series>...]`). Wide dataframes work perfectly for Cartesian charts, but make it impossible for other chart types.
    - Introduce a long dataframe shape (i.e. `<keys>..., <values>...`). This is a more scalable approach as we attempt to analyse multiple metrics or create non-series-based charts like sankeys and treemaps.
- Introduce merging tools that do transformations on all loaded items as a whole
- Compose transforms from verbs expressed as Polars expressions. There are two kinds of transforms:
    - Per-series applied at transform time, e.g. percentage change, rolling average, normalise
    - Cross-series applied at merge time, e.g. ratio, rank, benchmark, normalise at specific point
- The planner selects a handler, chooses a transformation recipe from a library, and fills in the path/query parameters
- Make serialiser per router
    - Make fields take lists whenever possible, expanding the chart config model while setting sensible defaults and making fields optional.

```mermaid
flowchart TD
    frontend["Frontend client"]
    path_handler["Path handler
    (per analysis type)"]
    query_model["Query model + validators
    (general)"]
    lookup_table["Lookup table"]
    merge["Merge (per data shape)"]
    serialise["Serialise (per router)"]
    echarts_model["Echarts model (per router)"]

    frontend -->|HTTP request with parameters| path_handler
    path_handler -->|HTTP request with parameters| query_model
    query_model -->|Parsed request| loader
    path_handler -->|metric| lookup_table
    path_handler -->|analysis type| transformer
    path_handler -->|analysis type| merge
    lookup_table -->|API, Endpoint, Schema, Fields to extract, Arguments needed| loader
    transformer -->|List of Dataframes| merge
    lookup_table -->|Index/keys| merge
    lookup_table -->|Metadata| serialise
    merge -->|Merged Dataframe| serialise
    serialise -->|Echarts config JSON| echarts_model
    echarts_model -->|Echarts config JSON| frontend

    subgraph "Utility wrapper called per data item (sharing `async` client)"
        loader["Loader (per data shape)"]
        transformer["Transformer (per data shape)"]
        loader -->|Dataframe| transformer
    end
```

### Agent orchestration phase
- Bespoke data loaders should be replaced with MCP servers in the next phase.
- The agent should not handle anything beyond the recipes available.
- The planning node of the agent pipeline should be fine-tuned to extract keywords, fetch the correct data and direct queries to the correct API endpoint that will analyse the data and serialise the output.

## Revisit if
- MCP is incapable of returning properly structured data that can be loaded into Polars.
- Transformation recipes must only be applied to data of the correct shape

## References
- [Tidy Data - Hadley Wickham](https://tidyr.tidyverse.org/articles/tidy-data.html)