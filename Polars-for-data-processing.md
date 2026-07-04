## Decision
Use the Polars library for processing raw data received from external APIs.

## Context
The backend fetches data from an external API and processes it into a JSON chart config to be rendered on the frontend.

## Reasoning
Polars is the new industry standard for data processing.
It boasts many advantages over Pandas, including cleaner syntax and a massive speedup in query execution from parallelisation.
But what drove me to switch is its superior type checking support.

### Type stubs
Consider the following code that attempts to call methods and functions on entries of a Pandas `DataFrame`.

```python
dates = pd.date_range('1/1/2000', periods=8)

df_pandas = pd.DataFrame(np.random.randn(8, 1),
                  index=dates, columns=['A'])

for timestamp, data in df_pandas.iterrows():
    print(timestamp.year, float(data))
```

The iterator yields a `Hashable` and a `Series[Any]`, so Pylance rightly complains that the methods do not exist.

However, Polars does not have the same problem.

```python
df_polar = pl.from_pandas(df_pandas, include_index=True)

for timestamp, data in df_polar.iter_rows():
    print(timestamp, float(data))
```

This is because it provides great [type stubs](https://medium.com/virtuslab/pandas-stubs-how-we-enhanced-pandas-with-type-annotations-1f69ecf1519e) out of the box, which are Python files that furnish the types of untyped libraries for static type checker.

While there is a [project](https://pypi.org/project/pandas-stubs/) to add type stubs to Pandas, it failed to work as expected. Furthermore, its documentation is non-existent and it risks having inconsistencies with the main library. Polars having it natively addresses both of these concerns.

### Lazy execution
Polars provides a [lazy API](https://docs.pola.rs/user-guide/lazy/) that allows evaluation to be delayed until it is needed.
This allows the numerous queries in the data pipeline to be executed together, which allows Polars to perform more query optimisations.
Lazy execution also allows schema errors to be spotted before queries are executed.

## Consequences
It is no longer sensible to use the yfinance library which returns Pandas DataFrames and convert them to Polars.
Instead, it is better to build a production-standard backend now instead of retrofitting it later.

I decided to use Financial Modelling Prep as the external API as it returns JSON, as is standard for production-standard APIs, and design the API carefully before building further.

## Trade-offs accepted
No significant tradeoffs, as I am merely bringing forward work from Phase 2.
Instead of creating a quick and dirty test endpoint as a proof-of-concept, I have decided to lay the foundations for a scalable production backend.