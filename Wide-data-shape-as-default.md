## Decision
Use wide data shapes as the default throughout the pipeline.

## Context
There are two broad layouts of data:
- Wide (i.e. `[<index>..., <values>...]`)

| Share | Date | Open | High | Low | Close |
|---|---|---|---|---|---|
| AAPL | 2026-01-01 | 52.213 | 56.325 | 52.213 | 56.325 |

- Long (i.e. `[<index>..., <key>, <value>]`)

| Share | Date | Key | Value |
|---|---|---|---|
| AAPL | 2026-01-01 | Open | 52.213 |
| AAPL | 2026-01-01 | Close | 56.325 |

## Reasoning
The wide shape works perfectly for Cartesian charts, while the long shape is more natural for non-series-based charts like sankeys and treemaps. From researching the data sources available to me, I observed that the vast majority of visualisations I can produce are Cartesian. In the interest of performance, the common case should be made as fast as possible. Long frames will require less efficient `group_by` and `over` over direct column operations.

When designing the data pipeline, I came across [Tidy Data (Hadley Wickham)](https://tidyr.tidyverse.org/articles/tidy-data.html), which recommends against having values as columns. For example, if we have a dataset on a company's revenue segmented by product, we should represent the revenue for each product as a key-value pair. Since the set of variables observed changes greatly, using a long data shape could avoid the creation of sparse frames which are not memory friendly. However, the full series for each product segment with zeroes imputed for nulls is still needed for the display functions. The supposed memory disadvantage can be avoided by using Polars's lazy interface, so that memory is not actually needed for much of the pipeline.

I found that most non-series-based charts can be expressed using wide dataframes. For example, the breakdown of market capitalisation by sector and industry can be done by producing a wide dataframe with schema `[company, sector, industry, market cap]`, then using a serialiser to produce the tree needed for rendering.

## Revisit if
- [Support for long data shapes](https://github.com/szeyoong-low/canary/issues/36) is necessary