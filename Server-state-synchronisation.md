## Decision
-
-

## User experience flows (browser navigation)
### Home page
- Unauthenticated and suspended users (the latter are to be logged out immediately): simple hero section + paginated public reports

- Authenticated users: a personal home page showing public reports and reports they have at least explicit read-access to

<table>
    <tr>
        <td width="500" align="center"><img src="./home-page-authenticated.png" alt="Home page for authenticated users" width="500"/></td>
    </tr>
<table>

### Reports
> To start off simple, I will make reports append-only (existing content is immutable, but metadata is mutable). I will not support collaboration features, so everyone is the sole owner who can access their private reports. Reports can be made public or private anytime.

- `/report`: users will find options to start a blank report or continue from an existing one (not supported yet). A new [report](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) is created the user is navigated to the report page (see below). It gets a default title `Untitled` that they can rename. This makes sure mutating operations are triggered by users explicitly instead of by page navigations, otherwise refreshes, prefetches, and link-hover preloading will spawn orphan rows.

- `/report/<valid-uuid>`: the backend runs an authorisation check before returning the existing report. Unauthorised users should get the industry-standard "403 forbidden: please contact the owners for access". It confirms the report's existence but doesn't give away its contents.

- Submit a prompt to generate a chart: requests to the backend's `agent` endpoint will also save the content generated to the database, register the container, and mount it.

> For now, the dataset is not stored (an empty JSON placeholder is stored. Note that datasets for rendering are already embedded within the chart config. The dataset for downloading and rendering are different in some cases, especially those for hierarchical charts) and the "prose" is just the user prompt (until I figure out a sensible way to do summaries over SSE)

### Sidebar
> TODO: Show the last 10 reports accessed by the authenticated user

## Supporting REST CRUD endpoints
POST `/reports`
    - Create a new report with a placeholder title, make the creator an owner (granted by system)

PATCH `/reports/:id`
    - Change the title or visibility of an existing report (JSON body, query params are for filtering resources, not for sending information)

GET `/reports/:id`
    - Authors, title, all content containers of a single report

GET `/reports?view=preview&cursor=...&page-size=...`
    - Authors, title, first chart only
    - Return [cursor-paginated results](https://medium.com/@maryam-bit/offset-vs-cursor-based-pagination-choosing-the-best-approach-2e93702a118b) that satisfy the given access criteria

POST `/reports/:id/contents`
    - Generate a content container and save it to given position in an existing chart, shifting all other charts down by one position.

### Poor alternative: RPC-shaped
POST `/report-metadata`
PATCH `/report-metadata`
GET `/report-full`
GET `/report-preview`
POST `/agent`

## Server state synchronisation is the job of components
React Router's Data Mode offers a really neat way of [managing server state](https://reactrouter.com/explanation/state-management) on a single-page app.
- Route loaders allow me to pre-fetch content before rendering pages.
- "Fetcher" form actions let users can submit forms without browser navigation.

Form actions can be configured to avoid revalidation of the whole page. While this is a background fetch (not a full page load) and desirable in theory (make sure browser state reflects server state), it sits quite awkwardly with what is most natural for the backend and a smooth SPA experience. 

- When I click "load more" in a gallery, I want the button to be replaced with the results of the paginated fetch. I don't want to revalidate the rest of the page content as it will trigger a re-fetch of the previous content from `/report-preview`.

- When I submit a prompt, I want the prompt box to be replaced with the chart and insights returned. Revalidation will re-fetch the rest of the charts in the report from `/report-full`.

These pages are accumulated form submission results (a.k.a. infinite lists), not navigation-scoped state. We can't use the `fetcher.data` hack currently employed.

To achieve the infinite list effect, I will components as escape hatches:

- For galleries, I will use loaders to seed the page. Then, I can either append action results into local state or let a client cache own it. The latter is a more robust answer that allows a clean handover of responsibility after the initial page load. Claude suggested putting the pagination cursor in the URL, increasing the limit on accumulation, and navigating afterwards. The loader returning an ever-larger slice rather than the Nth page calls for refetching an ever-growing number of rows, which will cause visible performance slowdowns when users keep expanding the gallery. Having refreshes restore the expanded view, the back button collapse it, and shareable URLs are exactly behaviours I don't want on a home page whose URL shouldn't be changing every other minute (it looks very hackish, which is why we want to minimise browser navigations!).

- For reports, Claude pointed out that the pain of revalidation comes from charts carrying datasets inline and suggested I return container metadata (presumably the container mounts) and let each container fetch (and cache) its own content blocks. This makes revalidation a cheap metadata refetch, but the revalidation isn't meaningful and doesn't solve drifts. What if I support inserting a new container in the middle? Given the revalidated container mount mapping, we need to either re-fetch everything even though nothing has changed, or implement some logic to rearrange existing content. It also turns what is naturally one HTTP request into an N+1 problem (though connection pooling can get rid of redundant TLS handshakes).

> Note: Some components must handle fetching themselves. For example, those that receive streamed responses (not supported for now) cannot use form actions that expect non-streaming responses.

TanStack Query's `useInfiniteQuery` is the answer to these problems.

The trade-off for better performance and UX control is more work to ensure the frontend and backend are in sync. I would argue that this is easy. Rather than thinking of the frontend as a [cache for the backend](https://reactrouter.com/explanation/state-management), I would say it is a form submission interface. Users manipulate the backend through the frontend, so the frontend reflects the true state and the backend is just a persistent disk.

I regret using React Router as I ended up fighting the framework. Migrating to TanStack is on the cards.

> I noticed a weakness: why are we sending a whole chart with its embedded dataset just to render a thumbnail preview? The interactivity is unnecessary. It may be worth saving a [WebP](https://developers.google.com/speed/webp) preview. However, if a typical image is around 50-100 KiB, it is roughly the size of the [chart configs](https://github.com/szeyoong-low/canary/wiki/Managing-user-generated-content-with-a-database) themselves. Not a meaningful improvement.

## Session management
