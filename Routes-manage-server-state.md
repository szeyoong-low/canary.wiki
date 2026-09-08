## Decision
- Use React Router's routes and actions to manage server state synchronisation

## User experience flows (browser navigation)
### Reports
> To start off simple, I will make reports append-only (existing content is immutable). I will not support collaboration features, so everyone is the sole owner who can access their private reports. Reports can be made public or private anytime.

- `/report`: users will find options to start a blank report or continue from an existing one (not supported yet). A new [report](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) is created the user is navigated to the report page (see below), skipping any pre-fetching. It gets a default title `Untitled` that they can rename.
    - Refreshes, prefetch, and link-hover preloading all spawn orphan Untitled rows. Convention: create on first prompt submit (POST → redirect to /report/<uuid>), or POST-then-redirect from a "New report" button. Worth resolving before implementation.

- `/report/<valid-uuid>`: the backend runs an authorisation check before returning the existing report. Unauthorised users should get the industry-standard "403 forbidden: please contact the owners for access". It confirms the report's existence but doesn't give away its contents.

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

## Use React Router's routes and actions to manage server state synchronisation
React Router's Data Mode offers a really neat way of managing server state on a single-page app.

Route loaders allow me to pre-fetch content before rendering pages.

It also gives me "fetcher" form actions where users can submit forms without browser navigation. These can be configured to avoid revalidation of the whole page (unnecessary, though this is a background fetch, not a full page load).

Only some components need to handle fetching themselves. For example, those that receive streamed responses (not supported for now) cannot use form actions that expect non-streaming responses.