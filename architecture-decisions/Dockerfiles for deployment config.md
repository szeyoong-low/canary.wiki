## Decision
Use config-as-code to configure deployment, in particular by using Dockerfiles instead of platform-specific formats.

## Context
During the sandbox phase, I faced an issue with Railway that prevented an image of the repo from being uploaded.
The dashboard showed that I had run out of credits. It was caused by a bug fix for a major server backlog that caused all free builds to be paused.
Although the issue was resolved later, I realised that I need to make my deployments more portable in case a migration is needed.

## Reasoning
The most platform-agnostic approach is by writing a Dockerfile for each service that platform-specific config files will become wrappers for.
If I swap platforms, only these wrappers will have to change.

Avoiding use of the dashboard will give me full control over the entire deployment config without relying on platform-specific defaults.

## Consequences/Changes needed
- Rewrite Railway's `railway.toml` as a Dockerfile
- Create a Dockerfile for Vercel