## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is to provide a [report-like experience](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) for users. This requires implementing [authentication and authorisation](https://github.com/szeyoong-low/canary/issues/7).

## Database for metadata
### ER diagram
```mermaid
erDiagram
    User {
        UUIDv7 user_id PK
        enum platform_role
        timestamptz created_at
        timestamptz deleted_at "?"
    }

    Report {
        UUIDv7 report_id PK
        boolean public
        string title
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    "Report role" {
        UUIDv7 user_id PK,FK
        UUIDv7 report_id PK,FK
        enum role
    }

    "Content container" {
        UUIDv7 report_id PK,FK
        integer position PK
        integer chart_id FK
        integer prose_id FK
        integer dataset_id FK
        timestamptz created_at
        timestamptz deleted_at "?"
    }

    Chart {
        integer chart_id PK
        string stored_in
        string storage_ref
        integer size_bytes
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    Prose {
        integer prose_id PK
        string stored_in
        string storage_ref
        integer size_bytes
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    Dataset {
        integer dataset_id PK
        string stored_in
        string storage_ref
        integer size_bytes
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    Chart }o--|| "Content container" : comprises
    Prose }o--|| "Content container" : comprises
    Dataset }o--|| "Content container" : comprises

    "Content container" ||--o{ Report : contains
    User }o--|| "Report role" : "was granted"
    Report }|--|| "Report role" : "is accessed through"
```

<!-- - The three block tables are byte-for-byte identical. Chart, Prose, Dataset have the same six columns. Collapse to one Block table with a kind discriminator — that removes the exclusive arc and two tables, and adding a fourth block type later becomes a new enum value instead of a migration plus a new nullable FK plus an updated CHECK. -->

<!-- - Does Content container earn its keep? After that collapse it's Report ||--o{ Block, ordered by position. A container only pays for itself if it groups multiple blocks as a unit (a chart + its caption + its source dataset moving together). If that's the intent, state it — it's a good idea. If not, delete the table. -->

<!-- - position in the primary key makes reordering painful. Inserting between two blocks rewrites every subsequent row, and the unique constraint fights you mid-transaction unless it's deferrable. Use a fractional ordering key (LexoRank / fractional indexing) as a plain non-key column. -->

<!-- Say it: one FastAPI dependency resolving (user, report) → role, every route declaring its required role. Otherwise checks scatter across handlers and one gets missed. Postgres RLS is the alternative worth one line of consideration (and probably rejection — it's awkward with a single pooled app user). -->

<!-- - Concurrency: two tabs editing one report. Last-write-wins, or optimistic locking on content_last_modified_at? Cheap to decide now, expensive later. -->

Note: Cardinality constraints are stated in the "look-here" convention (cardinality markets adjacent to an entity indicate how many times it may appear in the relation)

### Guiding design principles and business logic
- If an app is the Solar System, the database is no doubt the Sun. Actions that users can take on the frontend almost always correspond to CRUD operations. The backend must support these operations and use the data contained within them to make decisions. It follows that making schema changes is tantamount to rebuilding the app (which I did at my internship). The fewer assumptions made about the schema, the more flexible it is to support feature changes without schema changes.

- Database disk space is [expensive](https://aws.amazon.com/rds/pricing/) (don't forget second-order costs like backups). It is meant to hold data that needs to be queried efficiently and frequently. Data that do not meet this bar should be relegated to [logs](https://github.com/szeyoong-low/canary/wiki/Observability-and-performance-monitoring) or object stores. A simple heuristic is that the database should capture stock, not flow. The exceptions are `content_last_modified_at` and `size_bytes`, which we frequently display on the frontend.

<!-- 1. "Never queried ⇒ don't put it in the database" conflates queryability with storage. For small blobs the DB is usually the cheaper and faster home. Chart configs and prose are probably a few KB each. In S3 that means:
- an extra network round trip per block on every report load (a 10-block report = 10 GETs, or one prefix listing plus 10 GETs)
- per-request billing, and S3 Standard-IA has a 128 KB minimum billable object size plus a 30-day minimum duration — so your line 166 lifecycle policy would likely bill a 3 KB chart config as 128 KB and cost you more, not less
- no transactional consistency: you cannot atomically create a container row and its blob

Suggested split: datasets → S3 (genuinely large, genuinely opaque), chart config + prose → jsonb/text columns in Postgres. That also kills the stored_in/storage_ref indirection for two of three block types. Your RDS storage cost anxiety is misplaced at MVP scale — 20 GiB minimum is $2.66/month and you will not fill it with JSON. -->

<!-- - Concurrency: two tabs editing one report. Last-write-wins, or optimistic locking on content_last_modified_at? Cheap to decide now, expensive later. -->

- A strong privilege hierarchy with fine grained permissions should be established and enforced upfront. This is a necessary foundation for any app with real users.

- The history of privilege changes (including platform role, report role, report visibility) should be logged by the application: when, what role, who changed it.

<!-- Actually, we may want to query it -->

- Soft deletion (`deleted_at`) before hard (`DELETE FROM`). This allows recovery within a grace period.
    - Note that every single query now needs `WHERE deleted_at IS NULL` and forgetting it once is a data leak. I will mitigate it by using an [SQL `VIEW`](https://medium.com/learning-sql/from-a-to-sql-a-comprehensive-overview-of-views-dbcc97548080)
    - Unique constraints also need to become partial indexes (`WHERE deleted_at IS NULL`) or a soft deleted row blocks reuse.

- Content containers are mounted at specific positions in a report (they are a weak entity). They hold non-nullable pointers to their constituent blocks, who can be modified individually and independently. (Non-nullability gives us a single source of truth on soft/hard deletion)

- Content blocks (the constituents of content containers) are not reusable. They are mutable, but if they are to be reused in a different container, a deep copy will be made.

- If you own a report, you own all the content containers within.

- IDs visible to user are held as UUIDv7 as sequential IDs leak how many reports exist and invite enumeration.

### PostgreSQL as database engine
My lecturer, the amazing [Peter McBrien](https://www.doc.ic.ac.uk/~pjm/), is a diehard fan of Postgres as it is most faithful to the ANSI SQL standard. Postgres is [incredibly versatile](https://www.youtube.com/watch?v=TdondBmyNXc) and [robust in production](https://www.prisma.io/dataguide/postgresql/benefits-of-postgresql).

> TODO: Look into alternatives

### Relational Database Service as database server
| | [RDS](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3) | [Aurora](https://aws.amazon.com/rds/aurora/pricing/) |
|---|---|---|
| Provisioning | On-demand  | Serverless scale-to-zero (fast scaling) |
| Availability | Single-AZ  | Multi-AZ (3 read instances) |
| Compute | $0.018/hour provisioned (db.t4g.micro) | $0.14/ACU hour used (billed per-second) |
| Storage | $0.133 per GB-month, min. 20 GiB (General Purpose SSD (gp2)) | $0.10 per GB-month (standard) |
| I/O | free | $0.20 per 1 million requests |

No backups for now.

While Aurora's serverless scale-to-zero is alluring, I'm worried about slow database starts ([usually 15s](https://aws.amazon.com/blogs/database/introducing-scaling-to-0-capacity-with-amazon-aurora-serverless-v2/), can be [up to 30s](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2-auto-pause.html) if inactive for 1 day) that damage first impressions of my app.

With RDS, I can [stop my database](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_StopInstance.html) in the wee hours of the morning using an EventBridge CRON job.

### Alternative considered: database container instance
Surprisingly, it doesn't save me a lot to run a container! [Fargate](https://aws.amazon.com/fargate/pricing/) costs $0.04656/vCPU hour and $0.00511/RAM GB hour to run. Taking the cheapest configuration (.25vCPU/512MiB) gets me roughly $0.014/hour. Since the container runs on serverless infrastructure, it must have a mounted storage volume to provide permanent storage. A [single-AZ Elastic Filesystem deployment costs](https://aws.amazon.com/efs/pricing/) $0.176/GB-Month (Standard) with a minimum billable file size of 128 KiB for storage and $0.03/$0.07/GB for elastic throughput reads/writes.

In the early stages of my project, I would prefer to have a full-dress rehearsal with RDS before deployment to avoid surprises with RDS-specific features in production.

### Alternative considered: Neon and Supabase
I've laid out my reasons in [Manage AWS and Cloudflare with Terraform](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform)

### No need for connection proxying
Given the volume of traffic I'm expecting, [connection pool exhaustion](https://howtech.substack.com/p/connection-pool-exhaustion-the-silent) is not a serious concern. Paying for the insanely expensive [RDS proxy](https://aws.amazon.com/rds/proxy/pricing/) is wholely unnecessary.

### Support CRUD operations through the existing backend
For now, I will do admin tasks by writing directly to the database, but I will create an admin console later. I will add logging once this is ready.

### To ORM, or not to ORM, that is the question
After considering the [arguments for using an ORM](https://dev.to/hamzaj/raw-sql-or-orms-why-orms-are-a-preferred-choice-3dcl) and my objections discussed below, I came to a middle path approach to use one but write raw queries myself. I will use [SQLAlchemy Core and Alembic](https://medium.com/@evembijo/beginners-guide-to-alembic-and-sqlalchemy-in-python-manage-your-database-like-a-pro-9395b5b5080d) to take advantage of their rich features, including a database client, migration engine, connection pooling, transaction scoping, and result mapping.

#### Readability
I maintained queries and database schema written with both [Prisma](https://www.prisma.io/) and raw SQL at my internship. My gosh, were semantically simple ORM queries less readable than even the messiest SQL queries.

#### SQL injection
Using an ORM is not necessary to prevent injection attacks. Using a [prepared statement or stored procedure](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) is a robust way to ensure query parameters are never parsed as SQL.

> TODO: Consider input sanitisation

#### Performance
ORMs are notorious for generating highly inefficient queries that scale linearly in certain situations, such as [N+1 queries](https://medium.com/techtrends-digest/killing-the-n-1-query-problem-practical-fixes-and-the-real-trade-offs-7e816d9266f1). This is a latent problem that surfaces when my app scales. I'm comfortable working with SQL and I'm confident that I can write queries that avoid obvious pitfalls.

#### Migrations
These are just a collection of SQL `ALTER TABLE` scripts, managed analogously to Git commits, but I still need an engine to manage the tricky bits like ordering, logging migrations, catching edited migrations with checksums, and rollbacks.

#### Logging
In any case, every database write command should be logged by the backend.

### Seed database instances
Automation is key. When I built [my project with a Strapi backend](https://github.com/szeyoong-low/diner2050), I had to seed the database by hand. Ridiculous! Now that I fully control the database, I will never allow this abomination.

## Authentication and Authorisation
### Cognito as auth provider
I considered using [Cognito](https://aws.amazon.com/cognito/), AWS's native fully-managed service, but there are two issues:

- Auth provider lock-in is quite inevitable, but this is [especially the case with Cognito](https://www.propelauth.com/post/checklist-for-auth-migrations#do-you-have-user-ids-in-your-database-already-would-you-prefer-to-keep-those-ids-or-potentially-change-them). Cognito doesn't allow exporting of password hashes, so all users will need to change their passwords. Nonetheless, the coupling will be less severe than if I used platform-level plug-and-play integrations like [Neon Auth](https://neon.com/docs/neon-auth/overview) or [Supabase Auth](https://supabase.com/auth).

- Cognito has a very bad rep: 
[Manage AWS and Cloudflare with Terraform](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform)

### JSON web tokens
Validate in FastAPI middleware (~30 lines with PyJWT + a cached JWKS fetch). Will cross the bridge when I come to it.

## Object stores for user-generated content
Since we never query user-generated chart configs, JSON/JSONB is an overkill that bloats the database.

While Cloudflare's R2 offers [more competitive pricing](https://github.com/szeyoong-low/canary/wiki/Edge-delivery-of-static-content), I will go with S3 for tighter integration with my AWS-hosted backend (e.g. Gateway Endpoints). There are no [egress fees](https://aws.amazon.com/s3/pricing/) as the destination is an AWS resource in the same region (though there are [VPC egress fees](https://github.com/szeyoong-low/canary/wiki/Proactive-cost-management)).

S3 is a [regional resource](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/regional-services.html), so it is external to my VPC. I will access it through a [Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html), which is free, [unlike an Interface Endpoint](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html#types-of-vpc-endpoints-for-s3). It allows access to in-region resources through AWS's network without going through an Internet or NAT Gateway, though it still uses the S3 instance's public IP address.

Of course, S3 instances should block all public access and have a bucket policy scoped to my backend, which should be a proxy for every 

<!-- But if the browser fetches chart JSON via a presigned URL, that's internet egress and you pay. Which brings up a gap: how does the frontend actually get an S3 object? Presigned GET after an authz check, or proxy through FastAPI? That decision belongs in this doc and changes the cost model. -->

The Python backend will use the AWS SDK to connect to [databases](https://docs.aws.amazon.com/boto3/latest/reference/services/rds.html) and [object stores](https://docs.aws.amazon.com/boto3/latest/reference/services/s3.html).

As for lifecycle management, I will use [Standard](https://aws.amazon.com/s3/pricing/) for now (Intelligent Tiering costs money!). Later on, I will define a lifecycle policy that moves assets in private reports to Infrequent Access after 30 days.

## Differentiated user experience (later)
- Non-authenticated users can see sample charts on the landing page
- Sidebar and personal homepage show reports
- Retries (recoverable), prompt refinements (non-recoverable), error messages

## References
- [Why should you choose Postgres as your first Database?](https://medium.com/@destrex271/why-should-you-choose-postgres-as-your-first-database-17ece86988ab) (p.s. this guy is a gem on today's Internet: thoughtful sharings that are human-written for sure)