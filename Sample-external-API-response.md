## [Financial Modelling Prep](financialmodelingprep.com)

A typical wide dataset. This can be used as-is as every column is a variable name. Unused columns can be dropped later.
```json
[
	{
		"symbol": "BTCUSD",
		"name": "Bitcoin USD",
		"price": 111416.49,
		"changePercentage": 0.33705,
		"change": 374.27,
		"volume": 656809741,
		"dayLow": 110715.73,
		"dayHigh": 111929.37,
		"yearHigh": 126198.07,
		"yearLow": 66360.59,
		"marketCap": 2200058868410,
		"priceAvg50": 114156.7,
		"priceAvg200": 108462.445,
		"exchange": "CRYPTO",
		"open": 111042.22,
		"previousClose": 111042.22,
		"timestamp": 1761407984
	}
]
```

A typical long dataset. As discussed [Load flexibly transform deterministically](https://github.com/szeyoong-low/canary/wiki/Load-flexibly-transform-deterministically), the nested `data` field will simply be unnested but not unpivoted (turned into a key-value pair).

```json
[
	{
		"symbol": "AAPL",
		"fiscalYear": 2024,
		"period": "FY",
		"reportedCurrency": null,
		"date": "2024-09-28",
		"data": {
			"Mac": 29984000000,
			"Service": 96169000000,
			"Wearables, Home and Accessories": 37005000000,
			"iPad": 26694000000,
			"iPhone": 201183000000
		}
	}
]

```

## [Observatory of Economic Complexity (global trade)](https://oec.world/en/resources/api)
A long dataset nested in a JSON field. Top-level fields are not useful. `Year` and `Trade Value` should be a key-value pair.
```json
{
  "annotations": {
    "subtopic": "Trade",
    "table": "HS6 REV. 2017 (2018 - 2024)",
    "source_name": "BACI",
    "dataset_link": "http://www.cepii.fr/CEPII/en/bdd_modele/presentation.asp?id=37",
    "topic": "International",
    "dataset_name": "HS6 REV. 2017 (2018 - 2024)",
    "source_description": "Product Trade by Year and Country (HS 6-digit depth)"
  },
  "page": {
    "limit": 100,
    "offset": 0,
    "total": 5
  },
  "columns": [
    "Exporter Country ID",
    "Exporter Country",
    "Year",
    "Trade Value"
  ],
  "data": [
    {
      "Exporter Country ID":"euest",
      "Exporter Country":"Estonia",
      "Year":2019,
      "Trade Value":17258673642.0
    }
  ]
}
```

## [Kalshi (prediction markets)](https://docs.kalshi.com/welcome)
A wide dataset. Every field should become a column.
```json
{
  "ticker": "<string>",
  "candlesticks": [
    {
      "end_period_ts": 123,
      "yes_bid": {
        "open_dollars": "0.5600",
        "low_dollars": "0.5600",
        "high_dollars": "0.5600",
        "close_dollars": "0.5600"
      },
      "yes_ask": {
        "open_dollars": "0.5600",
        "low_dollars": "0.5600",
        "high_dollars": "0.5600",
        "close_dollars": "0.5600"
      },
      "price": {
        "open_dollars": "0.5600",
        "low_dollars": "0.5600",
        "high_dollars": "0.5600",
        "close_dollars": "0.5600",
        "mean_dollars": "0.5600",
        "previous_dollars": "0.5600",
        "min_dollars": "0.5600",
        "max_dollars": "0.5600"
      },
      "volume_fp": "10.00",
      "open_interest_fp": "10.00"
    }
  ]
}
```