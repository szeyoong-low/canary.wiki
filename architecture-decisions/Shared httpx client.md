## Decision
Create a single [`httpx.AsyncClient`](https://www.python-httpx.org/advanced/clients/) per incoming request in the endpoint handler and pass it down to all loader functions, rather than having each loader create its own client.

## Context
Each request to a backend endpoint fires multiple HTTP requests to the external API, all running concurrently via `asyncio.gather`.

## Reasoning

### Connection pooling
Opening an HTTP connection to a TLS-protected host requires two round-trips before any data is transferred: a TCP handshake and a TLS handshake. Together these add roughly 100–300 ms of latency per new connection.

`httpx.AsyncClient` maintains a **connection pool** — a set of open, reusable connections keyed by host. Once a connection to has been established, subsequent requests from the same client reuse it, skipping both handshakes.

**Caveat** Since `asyncio.gather` fires all external API calls at roughly the same time, connections cannot be reused *within* a single batch — each call needs a live connection and they all start before any complete.

The pool therefore establishes one connection per concurrent call (up to its maximum), just as individual clients would for that same batch.

The real benefit is **across successive requests to our endpoint**: the pool stays open between calls, so the next request finds warm connections ready and skips the handshakes entirely. Without a shared client each loader would tear down its connection on return, leaving no pool to inherit. This is the case since the loaders make their own API calls as well.

### Deterministic teardown
When `asyncio.gather` propagates an exception (the first task to raise causes the
call site to throw), **the other tasks are not automatically cancelled** — they
continue running in the background on the event loop until they complete. This
matters for cleanup.

If each loader owns its own `async with httpx.AsyncClient()`, the connections held
by those background tasks are not released until each task individually finishes.
In a busy server, failed requests can pile up background tasks, each holding open
connections that are invisible to the endpoint. How long they linger depends on
when the event loop gets back to them — this is non-deterministic.

With a single client managed by the endpoint's `async with` block:

```python
async with httpx.AsyncClient() as client:
    await asyncio.gather(task_a(client), task_b(client), ...)
# __aexit__ runs here whether gather raised or not, closing the pool immediately
```

The endpoint is the sole owner of the client. When `gather` exits — for any
reason — the `async with` block closes the pool synchronously and deterministically,
regardless of whether any background tasks are still referencing it.

## Consequences
Loader functions must accept `client: httpx.AsyncClient` as a parameter rather
than constructing one themselves. This is a minor coupling, but it makes the
dependency explicit and the functions easier to test in isolation (a test can pass
a pre-configured client or a mock).

## Trade-offs accepted
The current design creates a new client (and pool) per request. A further
optimisation is an application-level client, initialised once at startup via
FastAPI's lifespan and shared across all requests. This would keep connections warm
between requests from different users. It is not implemented now because a
lifespan-managed client adds deployment complexity and the performance difference
is negligible at Phase 1 traffic volumes.

## Revisit if
Phase 2 introduces an agent pipeline that fires many more FMP calls per request.
At that point an application-level client with a tuned pool size is likely worth
the added setup.
