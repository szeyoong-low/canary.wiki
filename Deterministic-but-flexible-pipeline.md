## Decision
Just like in real-world financial terminals, a fixed set of analysis and display functions can be applied to any of the data available (if it makes sense).

- Data transformations should be deterministic to maintain speed, reliability, and efficiency.
- Flexibility is achieved by having the path handler orchestrate loads and transformations using user input as arguments.
- Since metrics can share the same analysis functions, they are implemented as general and modular tools to maximise scalability.
- Other components of the pipeline should receive inputs according to interfaces as much as possible so that they do grow linearly with the number of metrics supported.

## Context
### Outline of backend architecture
The backend is a GET-only REST API only accessed by the frontend. It uses incoming HTTP requests to fetch data from an external data source before manipulating it and returning a chart config.

See [previous iterations of pipeline](https://github.com/szeyoong-low/canary/wiki/Previous-iterations-of-pipeline) for a deep dive of the previous two versions.

### Example analysis functions, display functions and metrics
- Comparison of competitors' P/E ratio: data loaded from multiple sources (ranking bump chart, time series with dynamic axis, indexed to 100, benchmark against group average)
    - Individual: customised merge to reconcile two data sources that are not easily aligned (price time series with latest quarterly earnings)
    - Collective: simple vertical stacking/horizontal alignment
- Company's revenue split by product segment (stacked area chart, share of total, ranking bump chart, time axis slider, simultaneous pie chart)
    - Individual: simple fetch from one source
    - Collective: only operate on a single entity's data to produce what is required by display function
- Market capitalisation/market share breakdown (treemap, sunburst)
    - Individual: preliminary fetch to get categories, then simple fetch per source
    - Collective: simple vertical stacking
- Market volatility and returns:
    - Individual: simple data fetch per source, transformations to produce 2 columns
    - Collective: simple vertical stacking/horizontal alignment

## Reasoning and consequences
### Anatomy of a request
- The metric and display function are passed as a path parameter. Analysis functions (along with other arguments) are passed as query parameters. For example,
    - Metric: share price
    - Analysis function(s) (optional): volatility, returns
    - Display function: cartesian (not to be confused with the `view` parameter below)
    - Request: `/share-price-eod/cartesian?analysis=returns&analysis=volatility&view=simple-time-series&symbol=AMZN&symbol=MSFT&...`
- There is currently only one router with one endpoint, which supports the *entire* terminal

### Design choices shaping backend pipeline
Most of the complexity lies in analysing individual entities as it may involve preliminary fetches, fetches from multiple data sources that need complex reconciliation, or multiple analysis functions. Merging multiple entities is relatively straightforward.

For simplicity, each request can only analyse one metric. A metric can still be a calculated value e.g. capex-revenue ratio. This best satisfies the semantics of REST by having endpoints house a single resource. The path handler orchestrate loads and transformations for each individual entity analysed using modular tools shared across metrics.

Each request is also restricted to producing a single chart config. A chart may still present different analysis of a single metric, such as the volatility and returns of a stock over time. We still allow having multiple charts within a single chart config, provided they use exactly the same data. For example, we may want to show both a stacked column chart and a pie chart of a company's revenue product segmentation, or have both a treemap and a sunburst of US market capitalisation broken down by industry. It is on the user to not clutter the output.

Since they have limited variation, the collective transforms and display functions can have rigid interfaces that the flexible path handlers must satisfy.

### Wide data shape as the default
There are two broad layouts of data:
- Wide (i.e. `[<index>..., <values>...]`)
- Long (i.e. `[<index>..., <key>, <values>...]`)

The wide shape works perfectly for Cartesian charts, while the long shape is more natural for non-series-based charts like sankeys and treemaps. From researching the data sources available to me, I observed that the vast majority of visualisations I can produce are Cartesian. In the interest of performance, the common case should be made as fast as possible. Long frames will require less efficient `group_by` and `over` over direct column operations.

When designing the data pipeline, I came across [Tidy Data (Hadley Wickham)](https://tidyr.tidyverse.org/articles/tidy-data.html), which recommends against having values as columns. For example, if we have a dataset on a company's revenue segmented by product, we should represent the revenue for each product as a key-value pair. Since the set of variables observed changes greatly, using a long data shape could avoid the creation of sparse frames which are not memory friendly. However, the full series for each product segment with zeroes imputed for nulls is still needed for the display functions. The supposed memory disadvantage can be avoided by using Polars's lazy interface, so that memory is not actually needed for much of the pipeline.

I found that most non-series-based charts can be expressed using wide dataframes. For example, the breakdown of market capitalisation by sector and industry can be done by producing a wide dataframe with schema `[company, sector, industry, market cap]`, then using a serialiser to produce the tree needed for rendering.

### Pipeline component overview
- **Fully general** - path handler, merger
- **Per external data source** - loader
- **Per display function** - serialisers, chart config model
- **Per metric** - metric generator
- **Per analysis function** - query model, transformer
- **Per view option** - artists

### Path handler
- The arguments needed for loading, transforming, and displaying data must be provided by users as query parameters validated with Pydantic models.
- Path handlers know which metric generator to call, which in turn know how to fetch data and process it preliminarily.
- Path handlers produce frames for each individual entity based on the request by calling analysis functions. These extract arguments from user input and plug them into transformation recipes.
- Path handlers merge individual frames, serialise the data, and add charts based on the request.

### Loader
- Loaders should become per external data source and output a single [Polars LazyFrame](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- They should tidy the data into a wide shape. See examples in [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-external-API-response) and see [Loaders specific to external data sources](https://github.com/szeyoong-low/canary/wiki/Loaders-specific-to-external-data-sources) for further details.

### Transformer
These are functions that input and output LazyFrames, made by composing transform verbs (which are Polars expressions). There are three kinds:
    - Metric creation: calculating a metric that forms the basis of all further analysis, e.g. capex-revenue ratio
    - Individual entity: further calculations based purely on the metric, e.g. percentage change, rolling average, normalise
    - Collective: further calculations that involve all individual entities, e.g. ratio, rank, benchmark
- Atomic and composite transform verbs will be stored in a library

#### Metric generation
- Takes no arguments, calls the loaders, and creates a LazyFrame with only three columns: `[symbol, key, value (metric)]`. The symbol column identifies the individual entity being processed, which is helpful for merging later on. There is no memory cost to having it if we use Polars's lazy API.

#### Individual transforms
- The input is a wide LazyFrame, which the transforms may only extend. Preferrably, they should not leave behind working columns
- Skipped if no analysis functions are provided

#### Collective transforms
- Takes place after merging
- This and merging are skipped if there's only one entity.

### Merger
- Use Polars `concat`, which folds `vstack` over the individual frames (they will have the same schema)

### Serialiser
Output the dataset to be embedded in the `data` field of the chart config and fill in all other fields (including the index and chart title)
- Cartesian: remove all non-displayed columns
- Tree: create parent-child relationships

### Artist
- Fill in the `series` field. For example, with the `data` field filled in, adding `line` and `pie` series will create the displayed charts

### Chart config model
- Fields should take lists whenever possible
- Expand the output model for chart configs while setting sensible defaults and making fields optional

### Journey of a single request
Excluding input and output validation models
```mermaid
flowchart TD
    frontend["Frontend client"]
    path_handler["Path handler"]
    loader@{ shape: procs, label: "Loader"}
    metric_gen["Metric generator"]
    transform_indiv["Individual transform"]
    merge["Merge"]
    transform_collective["Collective transform"]
    serialiser["Serialiser"]
    artist@{ shape: procs, label: "Artist"}

    frontend == "HTTP request" ==> path_handler
             == "User input" ==> metric_gen

    subgraph "Utility wrapper called per entity"
        metric_gen == "Query parameters" ==> loader
                   == "LazyFrames" ==> metric_gen
                   == "LazyFrame" ==> transform_indiv
    end

    transform_indiv == "List of LazyFrames" ==> merge
                    == "Merged LazyFrame" ==> transform_collective
                    == "LazyFrame" ==> serialiser
                    == "Chart config JSON template" ==> artist
                    == "Chart config JSON" ==> frontend

    transform_indiv -. "LazyFrame" .-> serialiser
    metric_gen -. "LazyFrame" .-> merge
    metric_gen -. "LazyFrame" .-> serialiser
```

## Future directions
### Analysing multiple metrics simultaneously
Just request multiple endpoints!

Since all requests return chart configs containing embedded series, they can be combined onto the same x-axis and legend on the client side. 

Alternatively, this can be done on the server side by introducing an endpoint that accepts a request body specifying which individual requests to make and combine. This would be ideal for when an agent parses client requests.

### Agent orchestration phase
The vision is for an AI agent to handle the query lifecycle, so that free-text prompts can be parsed into internal API requests and combined into the final output.

LangGraph is a framework for building stateful, multi-step AI workflows where each node is either an LLM call or a tool call (Python functions), and edges define the control flow between them. 

- **Planner node:** LLM parses query and forms an internal API request
- **Visualiser node:** uses tools to output JSON chart config, combining outputs from multiple requests if necessary
- **Storyteller node:** LLM streams a brief insight about the data over SSE

Each step yields an intermediate result the orchestrator passes on.
If data fetch fails, the graph can retry or ask the user for clarification.

- The agent should not handle anything beyond the recipes available.
- The planning node of the agent pipeline should be fine-tuned to extract keywords from the user prompt and form queries to the backend pipeline.

### MCP client
MCP is a standard protocol for exposing tools and data to an LLM.

If the planner agent is equipped with an MCP client, it can use MCP servers of external data sources that expose API endpoints as tools with schemas the model can call. For example, [Financial Modelling Prep](https://site.financialmodelingprep.com/developer/docs/mcp-server) has a server. This will make the planner node more effective.

The existing data pipeline should stay intact so that data manipulation is kept deterministic, cheap, and fast.

## Revisit if
- [Support for long data shapes](https://github.com/szeyoong-low/canary/issues/36) is necessary
- The combinations of analysis and display functions and their application to each metric needs to be restricted to avoid crashing the pipeline. The number of entities also needs to be suffficient for a particular collective transformation.
- Having all metrics at a single endpoint creates problems as we scale
- It is more effective to merge frames using `align_left`