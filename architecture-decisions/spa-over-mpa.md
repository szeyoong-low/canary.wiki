# Single page app with query parameters encoded in URL

## Decision
Build the frontend as a Single Page Application (SPA) using React Router v6.
Encode chart query parameters in the URL as search parameters rather than holding them in React component state.

## Context
- The core UI is a persistent dashboard (sidebar, chart panel, insight panel) that should be updated in place without full-page reloads.
- Charts should be shareable and bookmarkable.

## Reasoning
### SPA over MPA
The interaction model is a dashboard, not a content site.
A multi-page app (server-rendered per route) would require a full-page reload on every query, losing the highly responsive feel of a native financial terminal.
React Router v6 gives client-side navigation with a persistent layout shell.

### URL-encoded state over React state
Storing data about the chart as URL search params (e.g. `/terminal?tickers=NVDA&metric=price&years=5`) means:
- Charts are bookmarkable and shareable via URL.
- The browser back/forward buttons work correctly.
- On hard refresh, the query is not lost.
- Deep linking works out of the box.

The URL is the single source of truth for query state.
React Router's `useSearchParams` hook reads and writes search params.
On form submission, call `setSearchParams(newParams)` instead of `setState`.
On mount, read params to pre-fill the form.

## Consequences
- The `AppShell` component renders once and never unmounts; only the `<Outlet />` content swaps between routes.
- Do not add React Router until Phase 2 as Phase 1 is a single view with no routing needed. Use plain React state for the form in Phase 1, then migrate to `useSearchParams` when routing is introduced.
- In Phase 3, auth state is not managed by the URL.

## Revisit if
SEO becomes a requirement (e.g. public-facing chart pages that need to be indexed). Consider server-side rendering with Next.js and migrate the routing layer.