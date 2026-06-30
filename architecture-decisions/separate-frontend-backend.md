# Separate frontend and backend instead of Next.js

## Decision
Instead of having Next.js handle both frontend routing and backend API routes, they will be kept separate.

## Context
The frontend is a [single-page app](https://github.com/szeyoong-low/canary/wiki/spa-over-mpa) that only displays a dashboard.
The backend runs data pipelines and agent orchestration.

## Reasoning
I used Next.js in my [last project](https://diner2050.vercel.app/), but I want to learn about each part of the stack separately without being overly reliant on a single meta-framework.

This will allow me to work with the best tools for the job. For example, I can leverage Python's strong AI and data science ecosystem to build a great backend. Down the line, I will have the flexibility to explore other frameworks. If components only interact with one another via an interface, I can easily make big architectural changes to each one without breaking changes.