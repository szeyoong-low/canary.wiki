## Decision
Use uv to manage Python dependencies instead of plain pip.

## Context
The backend is a Python 3.12 FastAPI project. Dependencies need to be reproduced reliably on production servers.

## Reasoning
Plain pip with `requirements.txt` has two problems:
- `pip freeze` captures transitive dependencies alongside direct ones, making the file hard to maintain
- There is no cryptographic lock: version ranges can resolve differently across machines or deploys

uv solves both. It keeps `pyproject.toml` as the human-maintained list of direct dependencies, and generates `uv.lock` as a fully pinned, reproducible lock file. It is a drop-in replacement for pip and virtualenv written in Rust, and is significantly faster than pip or Poetry.

## Consequences
- `pyproject.toml` declares direct dependencies only.
- `uv.lock` must be committed to the repository so production servers and CI reproduce the exact same environment.
- Developers need to install uv.

## Trade-offs accepted
uv was released in 2024 and is newer than pip or Poetry. Community answers for edge cases may be thinner.
It is highly unlikely that this relatively small project premised on learning what's already out there runs into these.

## Sources
- [Why uv is the Best pip Alternative for FastAPI Projects (and How to Use It)](https://medium.com/@Smyekh/why-uv-is-the-best-pip-alternative-for-fastapi-projects-and-how-to-use-it-d77f5db93db2)
