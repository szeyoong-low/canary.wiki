## Deployment
- Frontend: [Vercel](https://canary.markets)
- Backend: [Railway](https://api.canary.markets)

## Tech stack overview
This is a full-stack web application with an AI agent orchestration layer.
 
| Layer | Choice |
|---|---|
| Frontend | React (TypeScript), Vite, React Router, Apache ECharts, Tailwind CSS |
| Backend | FastAPI, Python 3.12, httpx, asyncio, Postman, Pydantic |
| Data sources | Financial Modelling Prep |
| Data processing | polar |
| Deployment | Vercel (frontend), Railway (backend), Dockerfile (config-as-code), Cloudflare (DNS host, proxying) |
| Package manager | npm (frontend), uv (backend) |
| CI/CD | Git on GitHub |

## Key decisions made
- [Separate frontend and backend](https://github.com/szeyoong-low/canary/wiki/Separate-frontend-and-backend)
- [Single page app with URL query parameters](https://github.com/szeyoong-low/canary/wiki/Single-page-app-with-URL-query-parameters)
- [Squash merge for linear history](https://github.com/szeyoong-low/canary/wiki/Squash-merge-for-linear-history)
- [FastAPI as backend framework](https://github.com/szeyoong-low/canary/wiki/FastAPI-as-backend-framework)
- [Polars for data processing](https://github.com/szeyoong-low/canary/wiki/Polars-for-data-processing)
- [uv for Python dependency management](https://github.com/szeyoong-low/canary/wiki/uv-for-Python-dependency-management)
- [React TypeScript as frontend framework](https://github.com/szeyoong-low/canary/wiki/React-TypeScript-as-frontend-framework)
- [Dockerfiles for deployment config](https://github.com/szeyoong-low/canary/wiki/Dockerfiles-for-deployment-config)
- [Subdomain for API](https://github.com/szeyoong-low/canary/wiki/Subdomain-for-API)
- [GitHub Flow branch strategy](https://github.com/szeyoong-low/canary/wiki/GitHub-Flow-branch-strategy)