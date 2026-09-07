## Backend
### In-memory caching
ElastiCache Redis

Use cases:
- Data fetches from external APIs
- Egress from object stores
- User prompt sessions (this is a little awkward, as it's not exactly a chat. Summaries over SSE are postponed, so every LLM call is just a tool call. Doesn't read well. Not sure whether to send a dataset - huge, risk of hallucination, loss of structure, or image - questionable accuracy)

If a user asks a follow-up, what's the thread identity, where's the message history, and what happens to a long-running agent run when the HTTP connection drops? That's a different storage shape (append-only, high write volume, TTL-able)

### Code-level memoisation
Manual memoisation: resolving kinds
lrucache

### Container build layer caching
Dockerfile

## LLM calls - KV cache
System prompt, tools, prior turns
The cacheable content (tool schemas + system prompt) is genuinely static and sits at the front, with the only variable content (HumanMessage) last. That's the correct layout — caching is prefix-based, so a single varying token near the top would invalidate everything after it. @lru_cache on planning_node_llm also keeps the bound tool schemas from being regenerated.

Stateless, Breakeven point is one message, prefix is longer than minimum. This will be worth it if we make a report a session. Retries
Qwen's cache TTL is 5 minutes, multi-turn accumulation to amortise

Your model is qwen/qwen3-235b-a22b-2507:exacto. Per OpenRouter's caching docs, Qwen requires explicit cache_control breakpoints — unlike OpenAI/DeepSeek/Grok/Gemini, there is no implicit caching. You never send one, so nothing is ever written to cache, and the hit rate is structurally 0%, not "low".

LangChain won't insert it for you. SystemMessage(PLANNING_SYSTEM_PROMPT) in router.py:41 serialises to a plain string; you'd need the content-block form with a cache_control: {"type": "ephemeral"} marker on the last block of the stable prefix.

Limit to the system prompt for now

1. Your prefix isn't byte-stable across processes. ASSET_PRICE_DAILY_BASE_METRICS (loaders/constants.py:20) and friends are sets, and you f-string them straight into field descriptions (schemas.py:123, 162, 171). Python randomises string hashing per process, so {'open', 'high', ...} renders in a different order on every restart — and in a different order in each uvicorn worker. Caching keys on an exact token prefix, so every worker and every deploy starts cold. frozenset doesn't help; you need an ordered type (tuple) or a sorted() at render time.

2. Provider routing. A cache lives on one upstream provider's servers. :exacto selects across providers by tool-call accuracy; OpenRouter does apply sticky routing after a cached request, but the first request in a session can land anywhere, and providers that don't implement Qwen caching will simply never report a hit. Pinning via provider.order/only, or passing a session_id, makes this deterministic.

just involves dumping the conversation context into my internal cache and [sending it back to the inference provider on each turn](https://github.com/szeyoong-low/canary/wiki/Caching-optimisations) (or the whole report's content if it's a cache miss).

Sources: OpenRouter prompt caching (https://openrouter.ai/docs/features/prompt-caching), Anthropic's prefix-caching explainer (https://docs.claude.com/en/docs/build-with-claude/prompt-caching) (clearest description of why prefix stability matters).

## Frontend
Data retrieved from backend
React compiler, Tanstack
Etag, If-None-Match caching later at zero cost.
Must cache etag!
If-Match uses the strong comparison function, so a weak tag can never match — accepting one would mean every write fails mysteriously. (If-None-Match, for caching, is the one that permits weak.)
Consider how authentication can be cached

## Covered elsewhere
- CDN caching
- Build cache
- Caching efficiency of lrucache
- React compiler