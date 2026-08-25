## Services
To find out what you can do with it, check [this](https://github.com/szeyoong-low/canary/wiki/Services) out.

## Architecture
The frontend is hosted at [canary.markets](https://canary.markets), the backend at [api.canary.markets](https://api.canary.markets).

### Tech stack 
| Layer | Choice |
|---|---|
| Frontend | React (Compiler), TypeScript, Vite, React Router, Apache ECharts, Tailwind CSS, Base UI |
| Backend | FastAPI, Python 3.12, httpx, Pydantic, Postman |
| Data sources | Financial Modelling Prep |
| Data processing | Polars |
| AI agent | LangGraph, OpenRouter |
| Deployment | AWS, Cloudflare Workers, Terraform, Docker |
| CI/CD | Git, GitHub Actions, npm, uv, ruff, eslint, prettier |
| Testing | pytest asyncio, unittest mock |
| Coding agent | Claude Code (Skills, MCP) |
| Design & presentation | Figma, Mermaid, Lucidchart |

### Design choices
Read about how I made key design choices along the way [here](https://github.com/szeyoong-low/canary/wiki/Architecture).