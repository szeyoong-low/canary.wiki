## First iteration
[Pull request 26](https://github.com/szeyoong-low/canary/pull/26) gives a proof-of-concept backend pipeline.

### Weaknesses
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

### Design
- Routers are organised by metric analysed, then paths by type of analysis: `/<metric>/<analysis>/<query parameters>`
    - e.g. `/capex-revenue-ratio/time-series-benchmark?display=line&tickers=AMZN&tickers=MSFT&start=2021-01-01&end=2025-12-31&period=annual`

```mermaid
flowchart TD
    frontend["Frontend client"]
    path_handler["Path handler
    (per metric per analysis type)"]
    query_model["Query model + validators
    (per analysis type)"]
    merge["Merge"]
    serialise["Serialise (per analysis type)"]
    echarts_model["Echarts model (per chart type)"]

    frontend -->|HTTP request with parameters| path_handler
    path_handler -->|HTTP request with parameters| query_model
    query_model -->|Parsed request + Constants| loader
    transformer -->|List of Dataframes + Index| merge
    merge -->|Merged Dataframe + Metadata| serialise
    serialise -->|Echarts config JSON| echarts_model
    echarts_model -->|Echarts config JSON| frontend

    subgraph "Utility wrapper called per data item (sharing `async` client)"
        loader["Loader (per external endpoint group)"]
        load_polars["Load Polars (per external API)"]
        transformer["Transformer
        (per analysis type group)"]
        loader -->|Response + Schema + Args for processing data| load_polars
        load_polars -->|Dataframe| transformer
    end
```

## Second iteration
### Weaknesses
[Pull request 29](https://github.com/szeyoong-low/canary/pull/29) is a second iteration. Using display functions as an output proved to be flawed as most of the complexity lives in the data fetch and transformation of individual entities, yet I could not make simplifying assumptions about them. Attempting to support analysis for multiple metrics also caused unnecessary complexity as it amounts to handling multiple independent requests through a single endpoint.

### Structure of backend pipeline
Tools need to be more general and composable to improve scalability.
- **Fully general** - query model
- **Per display function (e.g. simple time series)** - path handler
- **Per external API + data shape** - loader
- **Per analysis function (e.g. volatility) + data shape (e.g. long vs wide)** - transformer
- **Per merge style (e.g. lengthen vs widen)** - merger
- **Per router (e.g. Cartesian charts)** - serialise, Echarts config

### Routers
- Each display function is available at a dedicated endpoint. Analysis functions and metrics are passed as path parameters
    - e.g. `/simple-time-series/share-price/volatility?symbol=AMZN&symbol=MSFT&start_date=2021-01-01&end_date=2025-12-31`
- Routers group similar display functions
    - e.g. line/bar charts vs treemap vs sankeys

### Endpoints
- Endpoints make no assumptions about what data they should fetch and which external API they should use. For example, the `simple-time-series` endpoint should handle all kinds of metrics e.g. capex-revenue ratio, bond yield spreads, stock price movements.
    - This can be achieved with a lookup table that takes the metric as a key and has the following values:

| Who | Determines |
|---|---|
| Metric (e.g. share price)  | - External APIs and their endpoints
|                            | - Query param dict builders |
|                            | - Merge styles |
|                            | - Merge styles |
|                            | - Merge index |
| Analysis function (e.g. volatility) | - Transformation recipes (functions that input and output LazyFrames) |
| Both | - Arguments to transformation recipes (dict) |
| Ignore for now           | - Chart title (use a default) |
|                          | - Expected data shape (default to wide) |
|                          | - Merge index name (use a default) |

    - In the next phase, this will be replaced by a planner LLM equipped with an MCP client.

- Allow query models to receive any subset of a group of common parameters
    - Expand the model while setting sensible defaults and making fields optional
    - Pydantic is focused on type checking and semantic checking (e.g. start date must come before/on end date)
    - Endpoints use the lookup table to construct query parameters for external API fetches from the query parameters received

### Data shapes
There are two broad layouts of data:
- Wide (i.e. `[<index>..., <values>...]`)
- Long (i.e. `[<index>..., <key>, <values>...]`)

The wide shape works perfectly for Cartesian charts but makes it difficult for other chart types. The long shape will enable the creation of non-series-based charts like sankeys and treemaps (may not be necessary, we can leave it to be a collective transform). From researching the data sources at my disposal, I realised that the vast majority of visualisations I can produce are Cartesian. In the interest of performance, the common case should be made as fast as possible. Long frames will require the use of `group_by` and `over` instead of direct column operations.

When planning out the data pipeline, I read [Tidy Data (Hadley Wickham)](https://tidyr.tidyverse.org/articles/tidy-data.html), which recommends against having values as columns. For example, if we have a dataset on a company's revenue segmented by product, we should represent the revenue for each product as a key-value pair. Since the set of variables observed changes greatly, using a long data shape could avoid the creation of sparse frames which are not memory friendly. However, the full series for each product segment with zeros imputed for nulls is still needed for the serialisation. The supposed memory disadvantage can be avoided by using Polar's lazy interface, so that memory is not actually needed for much of the pipeline.

As such, the wide shape will be used as the default, though support for the long shape will be [considered later](https://github.com/szeyoong-low/canary/issues/36).

### Loaders
- Loaders should become per external API and output a single [Polars LazyFrame](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- They should tidy the data into a wide shape. See examples in [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-external-API-response) and see [Loaders specific to external APIs](https://github.com/szeyoong-low/canary/wiki/Loaders-specific-to-external-APIs) for further discussion.

### Transformers
- Compose transforms from verbs expressed as Polars expressions. There are two kinds:
    - Per-series applied at transform time, e.g. percentage change, rolling average, normalise
    - Cross-series applied at merge time, e.g. ratio, rank, benchmark, normalise at specific point
- Standard transforms used in analysis functions will be stored in a library

#### Individual transforms
- Multiple datasets may need to be loaded for a single entity. We need to transform each fetched dataset individually and merge all of them together.
    - For example, to compute a P/E ratio from scratch, the stock price, net income, and total outstanding shares need to be fetched from three different endpoints.
- The output should be a wide LazyFrame, and the identifying index should be included. This takes care of the case if there are multiple metrics needed. There is no cost to having these extra columns if we use Polar's lazy API.

#### Collective transforms
- Allow the merger to transform all individual entities as a whole
- The output should be ready for serialiser's consumption

### Serialiser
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

## Third iteration
[Pull request 42](https://github.com/szeyoong-low/canary/pull/42) is a huge breakthrough that reconceptualises the pipeline.

### Weaknesses
This can definitely work, but it made two unnecessary assumptions:
1. That we cannot analyse more than one "submetric". Take daily stock prices: as a consequence, if we want candlesticks, we can't apply any further analysis. Also, some collective transformations will mutate values for individual entities (e.g. rank) while others may not (e.g. benchmark against average).
2. Charts can be tacked on as series. This makes it difficult to space out multiple charts optimally and places a huge burden on the serialiser to initialise the many fields of a chart config.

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
- Cartesian: select displayed columns. It is unnecessary to drop unused columns as Polars lazy API will cull them eventually. There is no risk of column name clashes down the road. As per the contract, any other column can be assumed to not exist. If a later transformation creates a column with the same name, it will simply overwrite it.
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
