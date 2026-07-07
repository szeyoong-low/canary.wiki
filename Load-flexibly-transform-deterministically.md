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
- **Per metric per analysis type** (e.g. capex-revenue ratio time series benchmark) - path handler
- **Per analysis type** (e.g. time series benchmark) - query model, serialise
- **Per external API** (e.g. Financial Modelling Prep) - load Polars
- **Per external endpoint group** (e.g. financial statement-related) - loader
- **Per analysis type group** (e.g. financial statement one percentage) - transformer
- **Per chart type** (e.g. line graph) - Echarts config

This means that the backend's capabilities will be limited to the supported API endpoints. It will be impossible to expand coverage to even a small fraction of human curiosity, which defeats the purpose of having an agent to parse arbitrary queries as most queries cannot be handled with the available tools.

### MCP for data fetching
MCP is a standard protocol for exposing tools and data to an LLM.

If the planner agent is equipped with an MCP client, it can use MCP servers of external APIs that expose API endpoints as tools with schemas the model can call. For example, [Financial Modelling Prep](https://site.financialmodelingprep.com/developer/docs/mcp-server) has a server. This means that the model will extract keywords and make external API requests without needing custom loaders for each endpoint group.

However, custom data transformers and output serialisers are still needed. An LLM should never perform any data manipulation, so that they are deterministic, cheap, and fast.

## Consequences
### Restructuring of backend pipeline
Tools need to be more general and composable to improve scalability.
- **Fully general** - query model
- **Per display function (e.g. simple time series)** - path handler
- **Per external API + data shape** - loader
- **Per analysis function (e.g. volatility) + data shape (e.g. long vs wide)** - transformer
- **Per merge style (e.g. lengthen vs widen)** - merger
- **Per router (e.g. Cartesian charts)** - serialise, Echarts config

### Changes needed
#### Routers
- Each display function is available at a dedicated endpoint. Analysis functions and metrics are passed as path parameters
    - e.g. `/simple-time-series/share-price/volatility?entity=AMZN&entity=MSFT&start=2021-01-01&end=2025-12-31`
- Routers group similar display functions
    - e.g. line/bar charts vs treemap vs sankeys

#### Endpoints
- Endpoints make no assumptions about what data they should fetch and which external API they should use. For example, the `simple-time-series` endpoint should handle all kinds of metrics e.g. capex-revenue ratio, bond yield spreads, stock price movements.
    - This can be achieved with a lookup table that takes the metric as a key and has the following values:
        - External APIs and their endpoints
        - Query param dict builders
        - Expected data shape (ignore for now, default to wide), merge style
        - Transformation recipes (functions that input and output LazyFrames)
        - Arguments to transformation recipe (dict)
        - Merge index
        - Merge index name (ignore for now, use a default)
        - Chart title (ignore for now, use a default)
    - The endpoint is responsible for passing the display and analysis functions to the transformer and the merger
    - In the next phase, this will be replaced by a planner LLM equipped with an MCP client.

- Allow query models to receive any subset of a group of common parameters
    - Expand the model while setting sensible defaults and making fields optional
    - Pydantic is focused on type checking and semantic checking (e.g. start date must come before/on end date)
    - Endpoints use the lookup table to construct query parameters for external API fetches from the query parameters received

#### Data shapes
There are two broad layouts of data:
- Wide (i.e. `[<index>..., <values>...]`)
- Long (i.e. `[<index>..., <key>, <values>...]`)

The wide shape works perfectly for Cartesian charts but makes it difficult for other chart types. The long shape will enable the creation of non-series-based charts like sankeys and treemaps (may not be necessary, we can leave it to be a collective transform). From researching the data sources at my disposal, I realised that the vast majority of visualisations I can produce are Cartesian. In the interest of performance, the common case should be made as fast as possible. Long frames will require the use of `group_by` and `over` instead of direct column operations.

When planning out the data pipeline, I read [Tidy Data (Hadley Wickham)](https://tidyr.tidyverse.org/articles/tidy-data.html), which recommends against having values as columns. For example, if we have a dataset on a company's revenue segmented by product, we should represent the revenue for each product as a key-value pair. Since the set of variables observed changes greatly, using a long data shape could avoid the creation of sparse frames which are not memory friendly. However, the full series for each product segment with zeros imputed for nulls is still needed for the serialisation. The supposed memory disadvantage can be avoided by using Polar's lazy interface, so that memory is not actually needed for much of the pipeline.

As such, the wide shape will be used as the default, though support for the long shape will be [considered later](https://github.com/szeyoong-low/canary/issues/36).

#### Loaders
- Loaders should become per external API and output a single [Polars LazyFrame](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- They should tidy the data into a wide shape. See examples in [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-external-API-response) and see [Loaders specific to external APIs](https://github.com/szeyoong-low/canary/wiki/Loaders-specific-to-external-APIs) for further discussion.

#### Transformers
- Compose transforms from verbs expressed as Polars expressions. There are two kinds:
    - Per-series applied at transform time, e.g. percentage change, rolling average, normalise
    - Cross-series applied at merge time, e.g. ratio, rank, benchmark, normalise at specific point
- Standard transforms used in analysis functions will be stored in a library

##### Individual transforms
- Multiple datasets may need to be loaded for a single entity. We need to transform each fetched dataset individually and merge all of them together.
    - For example, to compute a P/E ratio from scratch, the stock price, net income, and total outstanding shares need to be fetched from three different endpoints.
- The output should be a wide LazyFrame, and the identifying index should be included. This takes care of the case if there are multiple metrics needed. There is no cost to having these extra columns if we use Polar's lazy API.

##### Collective transforms
- Allow the merger to transform all individual entities as a whole
- The output should be ready for serialiser's consumption

#### Serialiser
- Make serialiser per router
    - Make fields take lists whenever possible, expanding the chart config model while setting sensible defaults and making fields optional.

### Journey of a single request
```mermaid
flowchart TD
    frontend["Frontend client"]
    path_handler["Path handler\n(per display function)"]
    query_model["Query model + validators\n(general)"]
    loader@{ shape: procs, label: "Loaders\n(per external API + data shape)"}
    merge_indiv["Merge (per merge style)"]
    transform_indiv["Individual transform\n(per analysis function +\ndata shape)"]
    merge_collective["Merge (per merge style)"]
    transform_collective["Collective transform\n(per analysis function +\ndata shape)"]
    serialise["Serialise (per router)"]
    echarts_model["Echarts model (per router)"]

    frontend -->|HTTP request with parameters| path_handler
             -->|HTTP request with parameters| query_model
             -->|Parsed request| loader

    subgraph "Utility wrapper called per entity"
        loader -->|"List of LazyFrames"| merge_indiv
               -->|"Merged LazyFrame"| transform_indiv
    end

    transform_indiv -->|List of Lazyframes| merge_collective
                    -->|Merged LazyFrame| transform_collective
                    -->|List of series| serialise
                    -->|Echarts config JSON| echarts_model
                    -->|Echarts config JSON| frontend
```

### Agent orchestration phase
- Bespoke data loaders should be replaced with MCP servers in the next phase.
- The agent should not handle anything beyond the recipes available.
- The planning node of the agent pipeline should be fine-tuned to extract keywords, fetch the correct data and direct queries to the correct API endpoint that will analyse the data and serialise the output.

## Revisit if
- MCP is incapable of returning properly structured data that can be loaded into Polars
- The growing number of display functions will require endpoints to be reorganised under a greater number of routers
- [Support for the long data shapes](https://github.com/szeyoong-low/canary/issues/36) cannot be bolted on as a parallel pipeline.