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
- The metric, submetric, and display function are passed as path parameters. Analysis functions (along with other arguments) are passed as query parameters. For example,
    - Metric: share price (end-of-day)
    - Submetric: vwap (volume-weighted average price)
    - Analysis function(s) (optional): volatility, returns
    - Display function: cartesian (not to be confused with the `view` parameter below)
    - Request: `/share-price-eod/vwap/cartesian?analysis=returns&analysis=volatility&view=simple-time-series&symbol=AMZN&symbol=MSFT&...`
- There is currently only one router with one endpoint, which supports the *entire* terminal

### Design choices shaping backend pipeline
Most of the complexity lies in analysing individual entities as it may involve preliminary fetches, fetches from multiple data sources that need complex reconciliation, or multiple analysis functions. Merging multiple entities is relatively straightforward. As such, we would like to make as many simplifying assumptions and hardcoded elements as needed here to make it tractable.

For simplicity, each request can only analyse a single submetric on a single x-axis. This best satisfies the semantics of REST by having endpoints house a single resource. The path handler orchestrate loads and transformations for each individual entity analysed using modular tools shared across metrics.

Each request is also restricted to producing a single chart config. A chart may still present different analysis of a single submetric, such as the volatility and returns of a stock over time. We still allow having multiple charts within a single chart config, provided they use exactly the same data. For example, we may want to show both a stacked column chart and a pie chart of a company's revenue product segmentation, or have both a treemap and a sunburst of US market capitalisation broken down by industry. It is on the user to not clutter the output.

Since they have limited variation, the collective transformations and display functions can have rigid interfaces that the flexible path handlers must satisfy.

### Pipeline component overview
- **Fully general** - path handler, merger
- **Per external data source** - loader
- **Per display function** - serialisers, chart config model
- **Per metric** - metric generator
- **Per analysis function** - query model, transformation
- **Per view option** - artists

### Path handler
- Path handlers call metric generators, which know how to fetch data and process it preliminarily.
- Path handlers produce frames for each individual entity by calling analysis functions in the request. These extract arguments from user input and plug them into transformation recipes.
- Path handlers merge individual frames, serialise the data, and add charts based on the request.

### Query model
- The arguments needed for loading, transforming, and displaying data must be provided by users as query parameters validated with Pydantic models.
- The path handler's Pydantic model declares only what it needs for orchestration, e.g. metric, submetric, analysis (list of names)
- It then passes the query parameters to the analysis functions, which have their own Pydantic models.

### Loader
- Loaders should become per external data source and output a single [Polars LazyFrame](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- They should tidy the data into a wide shape ([Wide data shape as default](https://github.com/szeyoong-low/canary/wiki/Wide-data-shape-as-default)). See examples in [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-external-API-response) and see [Loaders specific to external data sources](https://github.com/szeyoong-low/canary/wiki/Loaders-specific-to-external-data-sources) for further details.

### Transformation
These are functions that input and output LazyFrames, made by composing transformation verbs (which are Polars expressions). There are three kinds:
- **Metric generation:** calculating the submetric that forms the basis of all further analysis, e.g. capex-revenue ratio
- **Individual entity:** further calculations based purely on the submetric, e.g. percentage change, rolling average, normalise
- **Collective:** further calculations that involve all individual entities, e.g. ratio, rank, benchmark

If a column is for an individual entity only, it must be tagged with its name in the form `<entity>_<value>`. Otherwise, it is an aggregate over all entities.

Atomic and composite transformation verbs will be stored in a library.

A transformation should not leave behind "rough working" columns. We need to remove them at some point. We could select only displayed columns when serialising. Using Polars lazy API means they are never created in the first place. There is no risk of name clashes: as per the contract, any other column can be assumed to not exist. If a later transformation creates a column with the same name, it will simply overwrite it. However, we will need to update a list of displayed columns and thread it around. This nullifies any efficiency gains from exploiting lazy evaluation.

#### Metric generation
- Takes no arguments, calls the loaders, and creates a LazyFrame seeded with only two relevant columns: `[<key>, <entity>_<value>]`.

#### Individual transformations (analysis functions)
- The input is a wide LazyFrame, which the transformations may only extend.
- Skipped if no analysis functions are provided

#### Collective transformations (analysis functions)
- Takes place after merging
- The input is a wide LazyFrame, which the transformations may only extend.
- This and merging are skipped if there's only one entity.

### Merger
- Use Polars `concat`, which folds `align_frames` over the individual frames.
- We use `align_full` over `vertical_relaxed` as:
    - We eventually want individual columns for each series so that they can be plotted. While joining vertically seems more natural given that all data have the same schema, it produces a long frame. This forces me to use `group_by` or window calculations for collective transformations, and a pivot at the end to produce the necessary wide data for plotting
    - Given that all columns share a key, having wide data makes it straightforward to compute collective transformations, for example the average of a quantity.
- We use `align_full` over `align_left` because we cannot be sure which frame has all the keys. It is surprisingly common for there to be missing data, and we don't want to discard the data for all entities if data for one is missing. By making the terminal as informative as possible, we incur a performance cost.

### Serialiser
Output the dataset to be embedded in the `dataset.source` field of the chart config and fill in all other fields (including the index and chart title)
- Cartesian: simply convert the frame to the format ECharts expects
- Tree: create parent-child relationships

### Artist
- Fill in the `series` field. For example, with the `dataset.source` field filled in, adding `line` and `pie` series will create the displayed charts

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
    transform_indiv["Individual transformation"]
    merge["Merge"]
    transform_collective["Collective transformation"]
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
                    == "Chart config model template" ==> artist
                    == "Chart config model" ==> frontend

    transform_indiv -. "LazyFrame" .-> serialiser
    metric_gen -. "LazyFrame" .-> serialiser
```

## Future directions
### Analysing multiple submetrics simultaneously
Just request multiple endpoints!

Since all requests return chart configs containing embedded series, they can be combined onto the same x-axis and legend on the client side. 

Alternatively, this can be done on the server side by introducing an endpoint that accepts a request body specifying which individual requests to make and combine. This would be ideal for when an agent parses client requests.

Once caching of external fetches is done, no redundant fetches will be required. All the requests can be parallelised.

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
- The combinations of analysis and display functions and their application to each submetric needs to be restricted to avoid crashing the pipeline. The number of entities also needs to be suffficient for a particular collective transformation.
- Having all metrics at a single endpoint creates problems as we scale