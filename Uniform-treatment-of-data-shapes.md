## Decision
Make simplifying assumptions about the shape of data fetched from external APIs so that we do not need to distinguish between wide and long dataframes.

## Context
[Load flexibly transform deterministically](https://github.com/szeyoong-low/canary/wiki/Load-flexibly-transform-deterministically) describes two broad dataframe shapes:
- Wide (i.e. `[index, <series>...]`)
- Long (i.e. `<keys>..., <values>...`)

Wide dataframes work perfectly for Cartesian charts but make it impossible for other chart types. By [Introducing long dataframes](https://github.com/szeyoong-low/canary/issues/32), we can scale to analyse multiple metrics or create non-series-based charts like sankeys.

JSONs received from external APIs need to be loaded into Polars for transformation. Refer to [sample data](https://github.com/szeyoong-low/canary/wiki/Sample-data)

## Reasoning
- Since we are always getting JSONs, we can assume that the top level scalar fields are always independent and dependent variables, not values (as proposed by [Tidy Data](https://tidyr.tidyverse.org/articles/tidy-data.html#variables-are-stored-in-both-rows-and-columns)).

- We just need to turn any nested fields (converted by Polars into struct columns) into a key-value mapping using `unnest` and `unpivot`. If there's only one nested field, we will just melt them into the same `key-value` columns. We can start from the assumption that there's only one level of nesting.

- There is also no need to deal with cases in which no data is returned. The transformations can be expected to deal with it. For example, `[(pl.col(metric) * 100).round(2).alias(str(symbol))]` will give us the empty column desired if there is no `metric` column.

As such, we have no need to distinguish between long and wide dataframes.

## Revisit if
- The shape of data returned from other APIs differs substantially from FMP
- The downstream transformers are unable to handle the generality of the long dataframes.