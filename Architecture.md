# ARCHITECTURE.md
For decision rationale see [Architecture decisions](./architecture-decisions/).

## Deployment
- Frontend: [Vercel](https://canary.markets)
- Backend: [Railway](https://ccanary.markets/api/)

## Tech stack overview
This is a full-stack web application with an AI agent orchestration layer.
 
| Layer | Choice |
|---|---|
| Frontend | React (TypeScript), Vite, React Router, Apache ECharts, Tailwind CSS |
| Backend | FastAPI, Python 3.12, httpx, asyncio, Postman, Pydantic |
| Data sources | Financial Modelling Prep |
| Data processing | polar |
| Deployment | Vercel (frontend), Railway (backend) |
| Package manager | npm (frontend), uv (backend) |
| CI/CD | Git on GitHub |

## Key decisions made
- [Separate frontend and backend instead of Next.js](./architecture-decisions/separate-frontend-backend.md)
- [Single page app with query parameters encoded in URL](./architecture-decisions/spa-over-mpa.md)
- [Squash merge for linear history](./architecture-decisions/squash-merge-linear-history.md)