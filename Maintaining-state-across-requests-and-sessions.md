## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is to provide a [report-like experience](https://github.com/szeyoong-low/canary/wiki/Organise-charts-as-reports) for users. This requires implementing [authentication and authorisation](https://github.com/szeyoong-low/canary/issues/7).

## Database for metadata

### ER diagram
```mermaid
erDiagram
    User {
        integer user_id PK
        datetime created_at
        datetime last_modified_at
        datetime deleted_at "?"
    }

    "User role" {
        integer user_id PK,FK
        string user_role
        datetime set_at PK
    }

    Report {
        integer report_id PK
        string title
        datetime created_at
        datetime last_modified_at
        datetime deleted_at "?"
    }

    "Report role" {
        integer user_id PK,FK
        integer report_id PK,FK
        string report_role
        datetime set_at PK
    }

    "Report visibility" {

    }

    "Block mount" {
        integer report_id PK,FK
        integer block_id PK,FK
        integer position PK
        datetime created_at
        datetime deleted_at
    }

    "Content block" {
        integer block_id PK
        integer dataset_id FK
        integer chart_id FK
        integer prose_id FK
    }

    Dataset {
        integer dataset_id PK
        string storage_ref
        string stored_in
        datetime created_at
        datetime last_modified_at
        datetime deleted_at "?"
    }

    Chart {
        integer chart_id PK
        string storage_ref
        string stored_in
        datetime created_at
        datetime last_modified_at
        datetime deleted_at "?"
    }

    Prose {
        integer prose_id PK
        string storage_ref
        string stored_in
        datetime created_at
        datetime last_modified_at
        datetime deleted_at "?"
    }

    Dataset }o--|| "Content block" : comprises
    Chart }o--|| "Content block" : comprises
    Prose }o--|| "Content block" : comprises

    "Content block" }o--|| "Block mount" : has
    "Block mount" ||--o{ Report : contains
    User }o--|| "Report role" : has
    Report }|--|| "Report role" : "is accessed through"

    User }|--|| "User role" : has
```

### Guiding principles
- If an app is the Solar System, the database is no doubt the Sun. Actions that users can take correspond CRUD operations. The backend must support those operations and use the data contained within to make decisions. It follows that it is making schema changes is tantamount to rebuilding the app (I experienced this myself at work). The fewer assumptions made, the more flexible the database is to support feature changes without schema changes.

- Database disk space is [expensive](https://aws.amazon.com/rds/pricing/) (don't forget second-order costs like backups). It is meant to hold data that needs to be queried efficiently and frequently. Data that that do not meet this bar should be relegated to [logs](https://github.com/szeyoong-low/canary/wiki/Observability-and-performance-monitoring) and object stores.

### PostgreSQL as Database engine
My professor, the legendary [Peter McBrien](https://www.doc.ic.ac.uk/~pjm/), is a diehard fan of Postgres as it is most faithful to the ANSI SQL standard. Postgres is [incredibly versatile](https://www.youtube.com/watch?v=TdondBmyNXc) and [robust in production](https://www.prisma.io/dataguide/postgresql/benefits-of-postgresql).

### Relational Database Service over Container
A per-PR Postgres container in the same ECS cluster costs roughly nothing and gives you true DB isolation. You lose RDS-specific behaviour (backups, parameter groups, IAM auth) and need seed data — worth it only if the shared DB starts hurting.

Production database sizing, backups, and whether you want Aurora Serverless v2 (it can scale to zero now, but check the current cold-start behaviour before relying on it) are separate decisions for later

TCP port 5432 for DB

AWS SDK

## Support CRUD operations through the existing backend

## Authentication and Authorisation

### Cognito as auth provider
I will use AWS's native fully-managed service.

### JSON web tokens
Validate in FastAPI middleware (~30 lines with PyJWT + a cached JWKS fetch)

## Object stores for user-generated content
Since we never query user-generated content, JSON/JSONB is an overkill.

S3 buckets, data lifecycle manager

Gateway VPC endpoint - costs money

## Differentiated user experience
- Non-authenticated users can see sample charts on the landing page
- Sidebar and personal homepage show reports
- Retries (recoverable), prompt refinements (non-recoverable), error messages

## In-memory caching - ElastiCache Redis
Use cases:
- Data fetches from external APIs
- Egress from object stores
- User prompt sessions (this is a little awkward, as it's not exactly a chat. Summaries over SSE are postponed, so every LLM call is just a tool call. Doesn't read well. Not sure whether to send a dataset - huge, risk of hallucination, loss of structure, or image - questionable accuracy)