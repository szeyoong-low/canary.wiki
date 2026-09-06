## Decision
- Routes will manage fetches when new pages are loaded (usually CRUD reads and some creations).
- Components will manage fetches within a page (usually non-read CRUD operations and requests to backend data pipeline)

## Context
When an existing [report is retrieved](https://github.com/szeyoong-low/canary/issues/10) or other CRUD operations are needed, the backend's database endpoint (to be implemented) should be requested.

When new charts are to be generated, the frontend should request the backend's `terminal` API endpoint (or a future raw prompt endpoint for the [planner node](https://github.com/szeyoong-low/canary/issues/5)).

## Reasoning
By using React Router's Data mode, the route can fetch from the CRUD endpoint when a report page (ID in path) is requested, `useNavigation` allows us to pauses navigation until it resolves, and seed the report page component with the associated charts and insights with `useLoaderData`. Errors can be handled with `errorElement`. Once data is handed off, it ceases serving as the source of truth.

To achieve the effect of a [single-page app](https://github.com/szeyoong-low/canary/wiki/Single-page-app), TanStack will be used by page components that involve CRUD operations (e.g. delete a chart and insight panel from a report) or chart generation. Actions will not be used as this triggers a full revalidation of the loaded data.

The sidebar form a persistent app shell that is not reloaded.

To [set up a basic UI](https://github.com/szeyoong-low/canary/issues/6) and [display the first demo charts](https://github.com/szeyoong-low/canary/issues/44), we will use a simplified version of this. There will be no loading by components. When we hit `/demo/1`, the React Router will fetch from the backend using a hardcoded HTTP request.