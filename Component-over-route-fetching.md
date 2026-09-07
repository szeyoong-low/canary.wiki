## Decision
- Encode the UUID of reports in the URL
- Route loaders handle initial fetch, components handle the rest

## URL encodes report UUID (e.g. `/reports/<uuid>`)
- Reports are bookmarkable and shareable via URL

- Browser navigation buttons and deep linking work out of the box

- No coupling between the frontend and backend
    - One frontend URL can display charts from multiple backend calls
    - The AI agent can resolve one prompt into multiple backend tool calls

- Each chart generated can be considered unique

## User experience flows
### Reports
> To start off simple, I will make reports append-only (existing content is immutable). I will not support collaboration features, so everyone is the sole owner who can access their private reports. Reports can be made public or private anytime.

- `/report`: a new [report](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) is created and its UUID is appended to the URL. It gets a default title `Untitled` that they can rename.

- `/report/<valid-uuid>`: the backend runs an authorisation check before returning the existing report

- Submit a prompt to generate a chart: requests to the backend's `agent` endpoint will also save the content generated to the database, register the container, and mount it.

> For now, the dataset is not stored (an empty placeholder is stored) and the "prose" is just the user prompt (until I figure out a sensible way to do summaries over SSE)

### Home page
- Unauthenticated and suspended users (the latter are to be logged out immediately): simple hero section + paginated public reports

- Authenticated users: a personal home page showing public reports and reports they have at least explicit read-access to

<table>
    <tr>
        <td width="500" align="center"><img src="./home-page-authenticated.png" alt="Home page for authenticated users" width="500"/></td>
    </tr>
<table>

### Sidebar
> TODO: Show the last 10 reports accessed by authenticated users

## Route loaders handle initial fetch, components handle the rest
React Router's Data Mode allows routes a single loader to fetch content for rendering when it is navigated to as well as a single form action. I will use the loader to fetch existing charts, but all subsequent requests will be handled by page components. Form actions will not be used as it triggers a full revalidation of the loaded data, which defeats the purpose of a [single-page app](https://github.com/szeyoong-low/canary/wiki/Single-page-app).