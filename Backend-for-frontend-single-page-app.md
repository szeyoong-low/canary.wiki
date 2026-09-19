Read about implementation details:
- [Edge delivery of static content](https://github.com/szeyoong-low/canary/wiki/Edge-delivery-of-static-content)
- [Server state synchronisation using client cache](https://github.com/szeyoong-low/canary/wiki/Server-state-synchronisation-using-client-cache)

## Decision
- Build the frontend as a Single Page Application (SPA)
- Use a "backend for frontend" architecture
- Use Vite to build React written in TypeScript with React Compiler

## Context
The frontend gets charts by communicating over HTTP with a separate REST backend that orchestrates agents and runs data pipelines.

The Vite CLI offers three React variants: pure TypeScript, TypeScript + React Compiler, and React Router.

## Reasoning
### SPA over MPA
This app is more like a dashboard than a content site.
- When a new chart is generated, other charts and the sidebar should be unchanged.
- When navigating between pages, the sidebar should be unchanged.

Building it as a server-rendered multi-page app would require full-page reloads, losing the highly responsive feel of a native financial terminal.

## [Backend for frontend - no server-side features of meta-frameworks](https://reactrouter.com/explanation/backend-for-frontend)
I used Next.js in my [last project](https://diner2050.vercel.app/). Since it was a simple CRUD app, I could render components server-side and build all API functionality using API routes. These, along with the file-based routing, really messed with my understanding of the best practices in separating the concerns of a web application. It took me a while to figure out what is a Next.js abstraction and what is not. This time, I'm using React to focus on the fundamentals of components and routing without being overly reliant on a single meta-framework.

Having the frontend and backend interact via an interface affords me the freedom to make the best design choices for each without needing breaking changes. For example, I can leverage Python's strong data science ecosystem to build a backend optimised for my data pipeline.

It also enables a much more robust security setup as I can isolate access to external resources and databases to my backend, which keeps my frontend secret-free and users ignorant about backend processes.

### React Compiler
The React Compiler automatically inserts memoisation at build time, removing the need to write `useMemo`, `useCallback`, and `memo` manually. Memoisation is a simple yet potentially tedious optimisation that is not a priority given the large number of exciting features I have planned.

### React Router
React Router gives client-side shallow navigation with a persistent layout shell. However, React Router in the Vite CLI is a full-stack meta-framework that includes server-side rendering and server data loaders (framework mode), just like Next.js. It should just be added as a library (declarative or data mode).

## Revisit if
If SEO becomes more important than having no full-page reloads, consider server-side rendering with Next.js and migrate the routing layer.