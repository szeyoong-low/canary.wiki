## Decision
Keep loaders specific to each external API.

## Context
Currently, FMP is the only external API used, but I intend to expand to others once an MVP is ready.

[Load flexibly transform deterministically](https://github.com/szeyoong-low/canary/wiki/Load-flexibly-transform-deterministically) describes two broad dataframe shapes:
- Wide (i.e. `[<index>..., <values>...]`)
- Long (i.e. `[<index>..., <key>, <values>...]`)

JSONs received from external APIs need to be loaded into Polars for transformation.

## Reasoning
### Vast differences in data received
[Sample data](https://github.com/szeyoong-low/canary/wiki/Sample-data) from the external APIs I plan to use show great variance not only in the shape of data received, but also in the way they should be tidied. For example, for FMP, nested JSON objects should become key-value pairs, but for Kalshi, they should become columns. For Kalshi, all members of the top-level JSON object should stay as columns, but for OEC, they should be discarded. Trying to normalise all of them uniformly is an unsustainable approach that is vulnerable to significant differences in data from new APIs and breaking changes to existing ones.

### Simplifying assumptions
Separate treatment allows us to make simplifying assumptions about the shape of data fetched from each external API. For example, for FMP:

- Since we are always getting JSONs, we can assume that the top level scalar fields are always independent and dependent variables, not values (as proposed by [Tidy Data](https://tidyr.tidyverse.org/articles/tidy-data.html#variables-are-stored-in-both-rows-and-columns)).

- We just need to turn any nested fields (converted by Polars into struct columns) into a key-value mapping using `unnest` and `unpivot`. If there's more than one nested field, we will just melt them into the same `key-value` columns. We can start from the assumption that there's only one level of nesting.

- There is also no need to deal with cases in which no data is returned. The transformations can be expected to deal with it. For example, `[(pl.col(metric) * 100).round(2).alias(str(symbol))]` will give us the empty column desired if there is no `metric` column.

As such, we have no need to distinguish between long and wide dataframes.

## Revisit if
- A way to load from all external APIs in a uniform way emerges
- The downstream transformers are unable to handle the wide range of data shapes produced