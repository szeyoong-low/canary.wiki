## Services
To find out what you can do with it, check [this](https://github.com/szeyoong-low/canary/wiki/Services) out.

## Architecture
The frontend is hosted at [canary.markets](https://canary.markets), the backend at [api.canary.markets](https://api.canary.markets).

### Tech stack 
| Layer | Choice |
|---|---|
| Frontend | React (Compiler), TypeScript, Vite, React Router, Apache ECharts, Tailwind CSS, Base UI |
| Backend | FastAPI, Python 3.12, httpx, Pydantic, Postman (testing) |
| Data sources | Financial Modelling Prep |
| Data processing | Polars |
| AI agent | LangGraph, OpenRouter (Qwen3 235B A22B Instruct 2507) |
| Deployment | AWS, Docker (containerisation), Cloudflare (DNS host, proxying) |
| Package manager | npm (frontend), uv (backend) |
| CI/CD | Git, GitHub (Actions), ruff, eslint |
| Testing | pytest (asyncio), unittest (mock) |
| Coding agent | Claude Code (Skills, MCP) |
| Design & presentation | Figma, Mermaid, draw.io (architecture diagrams) |

### Design choices
Read about how I made key design choices along the way [here](https://github.com/szeyoong-low/canary/wiki/Architecture).