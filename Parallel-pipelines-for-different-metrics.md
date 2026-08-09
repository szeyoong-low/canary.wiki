## Decision
Each endpoint can produce only series-based charts or only hierarchical charts.
The current backend organisation will be maintained. Tools will continue to be shared within and across these two different chart types.

## Context
Since writing [Deterministic but flexible pipeline](https://github.com/szeyoong-low/canary/wiki/Deterministic-but-flexible-pipeline), the pipeline has been extended from series-based charts to include hierarchical charts.

## Reasoning & consequences
While there are many similarities between the pipelines for series and hierarchical charts, their display functions are almost completely different and require different arguments. Display functions for hierarchical charts need to know the drilldown used, which is analogous but different from series charts' keys and entities (series charts can ultimately have only one key, "entities" depend on granularity of drilldown).

How transformations should be applied also depends on the chart type and the external endpoint. For example, market composition data for all desired industries can be obtained in a single fetch from FMP's stock screener, which eliminates the need for merging. In any case, individual transformations are row-wise oparations (e.g. price multiplied by volume) while aggregate transformations are taken over a single column (e.g. market cap percentage of total).

We also recognise that the same external API needs to be called differently based on whether a series or hierarchical chart is desired. Take [Trade data](https://oec.world/en/resources/api/intl-examples) for example. If we interrogate a [cube of trade data](https://api-v2.oec.world/tesseract/data.jsonrecords?cube=trade_i_baci_a_22) for trade in a product over time, we need the user to specify which specific product it is, but if we want a drilldown of the products traded in a single year, we need the user to specify the levels wanted. To avoid unwanted entanglements, we should not let a single endpoint handle both.