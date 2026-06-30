# Product roadmap

## Phase 1
### Goal
Basic full stack web app deployed to production. Able to fetch financial data from an external API, transform it, and chart a computed metric.

### Milestones
- [ ] Frontend and backend are deployed, Git CI/CD pipeline in place
- [ ] Design and document backend REST API endpoints
- [ ] A single backend endpoint data pipeline that accepts a JSON query, fetches data, cleans it, and returns it as an Apache ECharts config JSON
- [ ] A single page on the frontend that displays a chart with the processed data

### Done when
User loads the page and gets a comparison of the Big 5 hyperscalers' capex-to-revenue ratio.

## Phase 2
### Goal
Agentic workflow that takes a free-text query and uses a data pipeline to dynamically generate the answer.

### Milestones
- [ ] Planner node: LLM parses query and creates a plan for its successors
- [ ] Research node: uses python functions as tools to fetch data with extracted parameters
- [ ] Transformer node: uses python functions as tools to clean raw API data
- [ ] Visualiser node: outputs JSON chart config
- [ ] Storyteller node: streams a brief insight about the data over SSE
- [ ] Agent pipeline set up
- [ ] Chart and insight panel displayed at URL with search parameters embedded without a full-page refresh

### Done when
User enters a free-text query about the capex-to-revenue ratio of several companies and gets a bar chart comparison and a quick analysis streamed in real time.

## Phase 3
### Goal
Allow users to save their charts under their own accounts.

### Milestones
- [ ] Users must sign in to use the service
- [ ] Users' charts are saved to a PostgreSQL database as JSON blobs
- [ ] Sidebar and personal homepage show past charts

### Done when
Users have a personal dashboard of chart previews that they can click through.

## Phase 4
### Goal
Post-launch: Improve the user experience, performance, and security.

### Milestones
- [ ] Users can share charts publicly
- [ ] Non-authenticated users can see sample charts on the landing page
- [ ] Cache API and LLM calls
- [ ] Support more types of analysis on more endpoints
- [ ] Integrate more APIs: prediction markets, patents, scientific journals
- [ ] Dark mode toggle
- [ ] Mobile support
- [ ] Native apps for mobile and PC
- [ ] Enchanced search experience with live suggestions and ticker icons
- [ ] Fine tune planner API to handle queries beyond the types of analysis supported
- [ ] Rate limiting
- [ ] Allow raw data to be viewed and downloaded