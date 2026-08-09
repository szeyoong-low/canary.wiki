## Decision
Move the specification of analysis functions from linear composition to directed acyclic graphs.

## Context
With the [Pivot backend away from REST](https://github.com/szeyoong-low/canary/wiki/Pivot-backend-away-from-REST) completed, the data pipeline will no longer be exposed as a REST API. This affords me the freedom to change its interface as I see fit.

[Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline) requires that analysis functions be composed linearly. This simplicity is helpful for initial developmentof the pipeline and AI agent, but presented severe limitations on what charts can be supported.

The results from using [open source models to call tools](https://github.com/szeyoong-low/canary/wiki/Open-source-models-call-tools) have been very encouraging. Most errors come from difficulties recognising subtle real-world context, such as making sure the base of an index is a trading day, not with output structure. This gives me room to increase the complexity of analysis functions that can be specified.

## Reasoning
Only after reading about [ETL pipelines](https://www.databricks.com/discover/etl) did I wake up to the challenge of my project. In industry, data analytics is a highly bespoke exercise driven by what data is available and what it looks like. When I was at BCG, we loaded raw data into separate Excel sheets before building waterfall charts with formulas that referenced specific rows and columns. The chatbot interface and declarative approach to charting means that I need to tackle data ingress and data transformation simultaneously. The data transformation is specified as analysis functions, while the data loading is specified through the metric group and some of the analysis functions (i.e. all individual transformations with no dependencies). Unlike Excel and SQL, it is a lazy pull-based dependency query plan rather than a query syntax for materialised relations.

The essence of the backend's data analysis work is composable column operations, nothing more and nothing less. The flat composition used up till now is [elegant and directionally correct](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline), but is inadequate for the following common operations:

- **Weighted mean:** requires two individual transformations which may be compositions of transformations themselves (e.g. returns weighted by market cap) - post-merge
- **Ratio:** should be able to take any two transformations, individual or aggregate - pre- or post-merge
- **Weighted mean index:** an individual transformation is applied to a aggregate transformation - post-merge
- **Gap to leader:** an individual transformation that takes an individual and aggregate transformation as arguments - post-merge
- **Rank:** an individual transformation post-merge

Furthermore, if two analysis functions share the same parameters, we are forced to [pass them the same arguments](https://github.com/szeyoong-low/canary/wiki/Pivot-backend-away-from-REST) as every argument is passed in the bag of keyword arguments.

## Standardise terminology
- "Analysis function" is now the favoured term. No more use of "transformation" moving forward.
- The three types of analysis functions are "base metrics", "linear functions", and "aggregate functions"
- The four types of scope are "BASE", "INDIVIDUAL", "COLLECTIVE", "ANY"

## Changes needed
The most accurate characterisation of the composable column operations we seek to perform is as a directed acyclic graph (DAG). To apply an analysis function, all of its dependencies must be present. We must start with analysis functions and base metrics that have no dependencies before moving on to their dependents. The solution is to find a topological sort of the analysis functions and execute the analysis functions in order.

### JSON array representation
Instead of a list of strings, analysis functions will be represented as a JSON array.

I initially thought of a cute trick:
- Dependencies will be referenced by their array index. No duplication, no complex recursive structure (Claude suggested an expression tree - yucks!).

- The only other common field is `name`. If it is a string, it will be displayed in the output dataset and the chart with that column name, otherwise it will be given a synthetic name as it is just rough working that will be discarded later.

```json
[
    {
        "analysis": "weighted-mean",
        "name": null,
        "metric": 3,
        "weight": 2
    },
    {
        "analysis": "index-to-date",
        "name": "Market cap-weighted price index",
        "metric": 5,
        "base": 100,
        "reference": 2026-01-02
    }
]
```

But I realised that it would be better to identify columns by their string names.

```json
[
    {
        "name": "Market cap-weighted average share price",
        "show": false,
        "analysis": "weighted-mean",
        "metric": "Volume-weighted average price",
        "weight": "Market cap"
    },
    {
        "name": "Market cap-weighted price index",
        "show": true,
        "analysis": "index-to-date",
        "metric": "Market cap-weighted average share price",
        "base": 100,
        "reference": 2026-01-02
    }
]
```

It costs more tokens, but it is more than worth it:
- Indices require the model to "count" while emitting. Since they have no semantic meaning, models are bound to make mistakes.
- Fewer errors slip through the cracks: since the valid space of indices is dense but strings are sparse, an off-by-one index is probably valid but a slightly misspelled column name most likely isn't.
- Names survive edits if the model inserts mid-array on a retry.
- Logs and rejected inputs will be much more readable for both human reviewers and the model (when it retries)
- Databases and dataframe libraries identify columns by name. In Excel, duplicate column names have a nasty stench. It should be impossible to do this. It also saves us the effort of imputing synthetic names for columns holding rough working.

### Other changes
- Each JSON object can be validated against a discriminated union of Pydantic models with `analysis` as the discriminator.

There are three types of analysis functions:

| | Base metrics | Linear | Aggregate |
|--|--|--|--|
| Definition | Metrics readily available to a tool | Calculations involving a single entity | Calculations involving all individual entities |
| # output columns | One per input column/entity | One per input column/entity (`metric`) | Exactly one |
| Output scope | `Scope.INDIVIDUAL` | `Scope.COLLECTIVE` if all inputs resolve to `Scope.COLLECTIVE`, else `Scope.INDIVIDUAL` | `Scope.COLLECTIVE` |
| Supported | Not supported by all tools, and the supported set varies (listed in the field description) | Supported by all tools, though the supported set varies (listed in the union type) | Not supported by all tools, and the supported set varies (listed in the union type) |

We get each tool to declare the analysis functions they supports as a union, so that this is enforced at the type level. We cannot use `AggregateFunction` in the union, as it does not tell the model what it can use.

- Instead of executing some analysis functions before merging and others after, the seed frames will be pivoted and merged. All analysis functions will run on the full frame. With some smooth regex selectors, we can execute singular analysis functions in parallel! (Note that linear functions will preserve tags as `INDIVIDUAL` dependencies may or may not be tagged.) Linear functions should preserving the "entity tag" (i.e. `AAPL/`) of its input columns if present.

- What used to be top-level "optional" arguments will be bound locally to the analysis functions that require them. Documentation rollup is also much cleaner as there is no more need to construct model schemas by hand - simple inheritance will do.

- Fields recording dependencies (e.g. `metric`, `weight`) are annotated with `Scope` enums which are discoverable by reflection in `FieldInfo.metadata`. A base-class method gathers all dependencies. `Scope` describes the inputs and outputs of a analysis function. Dependencies referenced must match the `Scope` required by the field. (An entity is an individual stock, commodity, etc.)
    - `BASE`: is used by `BaseMetric` to reference a base metric
    - `INDIVIDUAL`: applies to a single entity
    - `COLLECTIVE`: applies to all entities
    - `ANY`: either `INDIVIDUAL` or `COLLECTIVE`

- We are able to validate the `Scope` of dependencies statically by drawing a fine distinction:
    - `Scope` describes the inputs and outputs of an analysis function
    - Linear and aggregate describe the behaviour of an analysis function

For example, whether ratio pertains to a single entitiy or all entities depends on its dependencies. However, ratio is just a linear function, so it never tries to aggregate `INDIVIDUAL` columns into a `COLLECTIVE` one.

- Tool calling already is structured output (which has a higher accuracy than simple text generation). We just need to make the type hint of `analysis` a non-empty collection of the discriminated union.

- Topological sorting is extremely simple with Python's standard library `graphlib.TopologicalSorter`. It takes mappings of the form `{node: {predecessors}}` and returns an iterator over the nodes. It raises an exception if cycles are present (including self-referencing).

- Tool schemas will still be built separately instead of being inferred from function signatures for two reasons:
    - We still want to reuse modular models like `DateRange` without nesting them
    - We still want a grab bag of arguments so that arguments don't need to be passed to the loaders or analysis functions that need them individually. This would be a nightmare for something like `MarketCompositionFilters`.

- The existing REST endpoints can be preserved, but they now pass all arguments as a JSON body using POST

- By implementing base metrics as analysis functions with `analysis=""`, we no longer need to weed them out. They must be named explicitly with a `BaseMetric` so that dependency referencing is strictly based on column names.

## Some observations
Python's OOP and type system are horrid.
- Types are imported as objects
- Abstract classes need abstract methods, you cannot declare that you are implementing a protocol (interface), and Literals are not considered subtypes of strings. So I couldn't make `AnalysisFunction` an abstract class that must have the discriminating field.
- Pylance doesn't enforce Liskov substitution in basic mode