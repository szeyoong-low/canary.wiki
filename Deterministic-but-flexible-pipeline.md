## Decision
Just like in real-world financial terminals, a fixed set of analysis and display functions can be applied to any of the data available (if it makes sense).

- Data transformations should be deterministic to maintain speed, reliability, and efficiency.
- Flexibility is achieved by having the path handler orchestrate loads and transformations using user input as arguments.
- Since different metric groups can share the same analysis functions, they are implemented as general and modular tools to maximise scalability.
- Other components of the pipeline should receive inputs according to interfaces as much as possible so that they do grow linearly with the types of metrics supported.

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
- The metric group and display function are passed as path parameters. Analysis functions (along with other arguments) are passed as query parameters. For example,
    - Metric group: daily share price
    - Display function: line
    - Analysis function(s): realised volatility of returns and returns on vwap (volume-weighted average price)
    - Request: `/asset-price-daily/line?analysis=vwap/returns/normalise&analysis=vwap/returns/realised-volatility&symbol=AMZN&symbol=MSFT&...`
- Only one router with a handler for each metric group is needed to support the *entire* terminal's interface. While it is possible to have only one handler, spliting them up simplifies the orchestration flow, allows us to make custom optimisations, and prevents unforeseen complications due to the coupling. There is some variation in the pipeline for each metric group, so the deep dive below will focus on that of time series, which is the most complete.

### Design choices shaping backend pipeline
Most of the complexity lies in analysing individual entities as it may involve preliminary fetches, fetches from multiple data sources that need complex reconciliation, or multiple analysis functions. Merging multiple entities is relatively straightforward. As such, we would like to make as many simplifying assumptions and hardcoded elements as needed here to make it tractable.

For simplicity, each request can only analyse one named group of entities uniformly on a single x-axis. This keeps the syntax of the request simple and best satisfies the semantics of REST by having each endpoint house a single resource. It also makes merging efficient by maintaining a constant key. This usually restricts the analysis functions to being closely related to the metric group, though we can still bring in non-related metrics without applying all the same analysis functions as long as they are on the same x-axis and don't require a custom specification of entities (e.g. benchmark against the price of gold). The path handler orchestrates loads and transformations for each individual entity analysed using modular tools shared across metric groups.

Each request is also restricted to producing a single chart config. We can still have multiple charts within a single chart config, provided they use the same data. For example, we may want to show both a stacked column chart and a pie chart of a company's revenue product segmentation, or have both a treemap and a sunburst of US market capitalisation broken down by industry.

Since they have limited variation, the collective transformations and display functions can have rigid interfaces that the flexible path handlers must satisfy.

### Pipeline component overview
- **Fully general** - chart config model
- **Per external data source** - loader
- **Per display function type** - serialiser
- **Per display function** - display function
- **Per metric group** - path handler, seeder, merger
- **Per analysis function** - query model, analysis function
- **Composable modules** - transformation verbs, model primitives

### Path handler
Two levels of orchestration
- Individual entities: Call analysis functions which extract arguments from user input and plug them into transformation recipes, fetching data if necessary.
- Collective: Call seeder, merge individual frames, serialise the data, and create chart.

### Query model
- The arguments needed for loading, transforming, and displaying data must be provided by users as query parameters validated with Pydantic models.
- The path handler's Pydantic model declares only what it needs for orchestration, e.g. metric group, analysis functions, display function
- It then passes the query parameters to the analysis functions, which have their own Pydantic models.

### Loader
- Loaders should become per external data source and output a single [Polars LazyFrame](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- They should tidy the data into a wide shape ([Wide data shape as default](https://github.com/szeyoong-low/canary/wiki/Wide-data-shape-as-default)). See examples in [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-external-API-response) and see [Loaders specific to external data sources](https://github.com/szeyoong-low/canary/wiki/Loaders-specific-to-external-data-sources) for further details.

### Decoder
If a query parameter describing a collection like an industry or a sector is provided, it may need to be decoded into its constituent entities.

### Seeder
The metric group path parameter may trigger an initial load of data that necessarily forms the basis of all further analysis, e.g. daily share price statistics. There are two ways to do this:

1. [Not allowed by most API endpoints] This operations is shared by all entities to minimise network bottlenecks (which is already reduced by having a connection pool). This seed is left unpivoted (long) as-is and referenced read-only by each individual entity's analysis functions. This makes merging fast as the key range is kept minimal as otherwise the entire schema of the seed frame will be the key range. Loads during individual analysis will be entirely independent, so as to avoid synchronisation headaches.

2. Each individual entity seeds itself and mutates the frame. It is easy to merge the frames later on as we tag every column that is not the key with the entity's name.

However, if there is no such data, this will be skipped and an empty frame will be used. For example, if the metric group is "company fundamentals", no load will be triggered as data can come from any number of endpoints (e.g. pre-calculated ratios vs raw financial statements).

In any case, the first frame loaded (by the seeder or analysis functions) will decide which keys are used for aligning. Every subsequent frame that seeks to be added to the main frame must contain this keyset, and only this keyset (so it must be wide, not long). Note that there may be multiple key columns, e.g. fiscal year and quarter.

### Analysis functions
These input and output wide LazyFrames without modifying existing columns, using a series of steps and their composites from a library (Polars expressions under the hood). They are specified as compositions of two kinds of transformations:

- **Individual entity:** base metrics or calculations involving a single entity, e.g. percentage change, rolling average, normalised
- **Collective:** calculations involving all individual entities, e.g. index to peer, rank, benchmark

For now, collective transformations cannot be composed further.

Columns for analysis of individual entities must be tagged with their names in the form `<entity>/<value>`. Otherwise, they are aggregates over all entities. `<value>` is the sequence of transformations involved, separated with a `/` (which is how analysis functions are specified).

They should not remove "rough working" columns or those of their dependencies. Since the columns displayed are known upfront, we can select only displayed columns when serialising. Using Polars lazy API means they are never created in the first place. There is no risk of name clashes: as per the contract, any column that is not a base metric or a transformation output can be assumed to not exist. If a later transformation creates a column with the same name, it will simply overwrite it. A neat side effect is that we avoid redundant data fetches. The following section will explain this.

#### Individual transformations
An analysis function must always be provided, even if it is to select a base metric for viewing. There are various levels, whereby lower ones depend on higher ones:
- Level 1: 
    - `vwap`: simply select for viewing, with no transformation
- Level 2: apply one transformation
    - `vwap/returns`
    - `bid+ask/spread`: requires `bid` and `ask`, one transformation (non-commutative)
- Level 3: applies two composed transformations
    - `vwap/returns/normalise`
    - `vwap/returns/realised-volatility`
- Level 4: applies three composed transformations
    - `vwap/returns/realised-volatility/normalise` 

Each level depends on its immediately precedecessor, which is the suffix. If this is not available in the current table, their computation will be triggered. If a base metric is not available from the initial load, it must be fetched and/or calculated. In other words, the dependency structure is a directed acyclic graph (DAG) and dependency resolution is recursive.

If the first transformation is a list (e.g. `bid+ask/spread`), the next transformation must take this number of arguments and fuse them into a single metric. Otherwise, the specification will become very complex and messy.

This is neat because:
- Since every level's output is consistently labelled, the predecessor search eliminates redundant external API fetches
- The transformations become fully composable and the user does not need to wait for us to build analysis functions. It is on them to use it sensibly: if you give a fool Microsoft Excel, you will get gibberish.

#### Collective transformations
- Takes place after merging. This and merging are skipped if there's only one entity.
- `vwap/returns/rank`: Always depends on an individual transformation or base metric. In this case, `vwap/returns` is first executed, and `vwap/returns/rank` will be added to a list of collective transformations to be executed later.

### Merger
- Right before merging, columns of individual entities must be prefixed with `<entity>/`
- Use Polars `concat`, which folds `align_frames` over the individual frames.
- We use `align_full` over `vertical_relaxed` as:
    - We eventually want individual columns for each series so that they can be plotted. While joining vertically seems more natural given that all data have the same schema, it produces a long frame. This forces me to use `group_by` or window calculations for collective transformations, and a pivot at the end to produce the necessary wide data for plotting
    - Given that all columns share a key, having wide data makes it straightforward to compute collective transformations, for example the average of a metric.
- We use `align_full` over `align_left` because we cannot be sure which frame has all the keys. It is surprisingly common for there to be missing data, and we don't want to discard the data for all entities if data for one is missing. By making the terminal as informative as possible, we incur a performance cost.

### Serialiser
Output the dataset to be embedded in the `dataset.source` field of the chart config
- Cartesian: simply convert the frame to the format ECharts expects
- Tree: create parent-child relationships

### Display function
- Fill in the `series` field, referencing `dataset.source` if necessary. For example, adding `line` and `pie` series will create the displayed charts.
- Fill in other fields (including the index and chart title)

### Chart config model
- Fields should take lists whenever possible
- Expand the output model for chart configs while setting sensible defaults and making fields optional

### Journey of a single request
```mermaid
flowchart TD
    frontend["Frontend client"]
    path_handler["Path handler"]
    decoder["Decoder"]
    seeder@{ shape: procs, label: "Seeder"}
    transform_indiv@{ shape: procs, label: "Individual transformation"}
    merger["Merger"]
    transform_collective["Collective transformation"]
    serialiser["Serialiser"]
    loader@{ shape: procs, label: "Loaders"}
    display["Display function"]

    frontend == "HTTP request" ==> path_handler
             == "User input" ==> decoder
             == "Entities" ==> seeder

    subgraph "Per entity"
        seeder == "LazyFrame" ==> transform_indiv
               == "User input" ==> loader
               == "LazyFrame" ==> transform_indiv
    end

    transform_indiv == "List of LazyFrames" ==> merger
                    == "LazyFrame" ==> transform_collective
                    == "LazyFrame" ==> display
                    == "LazyFrame" ==> serialiser
                    == "Chart config model" ==> display
                    == "Chart config model" ==> frontend
```

## Future directions
### Analysing multiple metric groups simultaneously (on a different x-axis)
Just request multiple endpoints!

Since all requests return chart configs containing embedded series, they can be combined on the client side. 

Alternatively, this can be done on the server side by introducing an endpoint that accepts a request body specifying which individual requests to make and combine. This would be ideal for when an agent parses client requests.

It would be best if all requests can be parallelised.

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
- The combinations of analysis and display functions and their application to each metric needs to be restricted to avoid crashing the pipeline. The number of entities also needs to be suffficient for a particular collective transformation.