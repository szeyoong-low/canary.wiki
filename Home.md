Welcome to the wiki page for canary!

## Services
To find out what you can do with it, check [this](https://github.com/szeyoong-low/canary/wiki/Services) out.

## Architecture
The frontend is hosted at [canary.markets](https://canary.markets), the backend at [api.canary.markets](https://api.canary.markets).

### Tech stack 
| Layer | Choice |
|---|---|
| Frontend | React (TypeScript), Vite, React Router, Apache ECharts, Tailwind CSS |
| Backend | FastAPI, Python 3.12, httpx, asyncio, Postman, Pydantic |
| Data sources | Financial Modelling Prep |
| Data processing | Polars |
| Deployment | Vercel (frontend), Railway (backend), Dockerfile (config-as-code), Cloudflare (DNS host, proxying) |
| Package manager | npm (frontend), uv (backend) |
| CI/CD | Git on GitHub |

### Design choices
Read about how I made key design choices along the way [here](https://github.com/szeyoong-low/canary/wiki/Architecture).