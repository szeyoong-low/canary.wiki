## Decision
Serve the API from an `api.` subdomain and the user-facing content from the domain.

## Context
The frontend and backend are built and hosted [separately](https://github.com/szeyoong-low/canary/wiki/Separate-frontend-and-backend).

Cloudflare is the DNS host. Namecheap is the domain registrar.

### Alternative considered: subdirectory
Requests to `/api/*` are forwarded to the backend server by a Cloudflare Worker and the response is streamed to the client.

## Reasoning
- CORS middleware is already in-place to address the browser's Same-Origin Policy during development.
- No proxy hop, which is unnecessary overhead.
- In industry, the subdomain pattern (e.g. `api.stripe.com`, `api.github.com`) is becoming more common.