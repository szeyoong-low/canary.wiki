## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is to provide a [report-like experience](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) for users. This requires implementing [authentication and authorisation](https://github.com/szeyoong-low/canary/issues/7).

This article is focused on the database. Read [part 2](https://github.com/szeyoong-low/canary/wiki/Identity-and-access-management) for details on the authentication and authorisation processes.

## Database for metadata and user-generated content
### ER diagram
```mermaid
erDiagram
    "App user" {
        UUIDv7 user_id PK
        string auth0_subject
        string display_name
        timestamptz created_at
        timestamptz deleted_at "?"
    }

    "Platform role ledger" {
        UUIDv7 granted_to_user_id PK,FK
        UUIDv7 set_by_user_id FK
        string role FK
        timestamptz set_at PK
    }

    "Platform role" {
        string role PK
        integer precedence "Initialise sparsely"
    }

    Report {
        UUIDv7 report_id PK
        string title
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    "Report visibility" {
        UUIDv7 report_id PK,FK
        UUIDv7 set_by_user_id FK
        boolean public
        timestamptz set_at PK
    }

    "Report role ledger" {
        UUIDv7 report_id PK,FK
        UUIDv7 granted_to_user_id PK,FK
        UUIDv7 set_by_user_id FK
        string role FK
        timestamptz set_at PK
    }

    "Report role" {
        string role PK
        integer precedence "Initialise sparsely"
    }

    "Content container" {
        UUIDv7 container_id PK
        UUIDv7 chart_id FK
        UUIDv7 prose_id FK
        UUIDv7 dataset_id FK
        timestamptz created_at
        timestamptz deleted_at "?"
    }

    "Content mount" {
        UUIDv7 container_id PK,FK
        UUIDv7 report_id FK
        bigint position "?"
    }

    "Text store" {
        UUIDv7 text_id PK
        string payload
        bigint size_bytes
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    "Blob store" {
        UUIDv7 blob_id PK
        jsonb payload
        enum type "chart | dataset"
        bigint size_bytes
        timestamptz created_at
        timestamptz content_last_modified_at
        timestamptz deleted_at "?"
    }

    "Text store" ||--|{ "Content container" : "has prose"
    "Blob store" ||--|{ "Content container" : "has chart"
    "Blob store" ||--|{ "Content container" : "has dataset"

    "Content container" ||--o| "Content mount" : "is mounted at"
    "Content mount" }o--|| Report : contains
    "Platform role" }o--|| "Platform role ledger" : "was granted"
    "App user" ||--|{ "Platform role ledger" : "was granted"

    "App user" ||--o{ "Report role ledger" : "was granted"
    "Report role" }o--|| "Report role ledger" : "was granted"
    Report ||--|{ "Report role ledger" : "is accessed through"
    Report ||--|{ "Report visibility" : "was given"
```

Notes:
- Cardinality constraints are stated in the "look-across" convention (not the "look-here" convention taught at Imperial)

### Guiding design principles and business logic
- If an app is the Solar System, the database is no doubt the Sun. Actions that users can take on the frontend almost always correspond to CRUD operations. The backend must support these operations and use the data contained within them to make decisions. It follows that making schema changes is tantamount to rebuilding the app (which I did at my internship). The fewer assumptions made about the schema, the more flexible it is to support feature changes without schema changes.

- Database disk space is [expensive](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3) (don't forget second-order costs like backups). It should be reserved for data that needs to be queried efficiently and frequently. Data that do not meet this bar should probably be relegated to [logs](https://github.com/szeyoong-low/canary/wiki/Observability-and-performance-monitoring) or object stores. However, in my case, I found that the datasets and chart configs (which embed datasets) I send to clients are seldom more than 100 KiB in size. Object stores charge for each I/O request and penalise small objects in some cases (S3 Standard-IA has a [128 KB minimum billable object size plus a 30-day minimum duration](https://aws.amazon.com/s3/pricing/)). RDS imposes a 20 GiB minimum storage capacity, so I pay $2.66 as a fixed cost that I might as well utilise. Database storage also avoids a network round trip for each content block. A nice side effect is that I can create a container row and its blocks atomically. I will use [JSONB over JSON](https://www.postgresql.org/docs/current/datatype-json.html) as it is a small write cost amortised over many reads.

- The history of privilege changes (including platform role, report role, report visibility), which should be stored as an immutable ledger in the database, not logs. Admins will regularly want to query them.

- A strong privilege hierarchy with fine grained permissions should be established and enforced upfront. This is a necessary foundation for any app with real users.
    - Need to bootstrap a non-assumable system user to grant permissions to the first admin, and then bootstrap the first admin
    - Platform roles: Admin, App user, Suspended
    - Report roles: Owner, Editor, Commenter, Viewer, Revoked

- Soft deletion (`deleted_at`) before hard (`DELETE FROM`). This allows recovery within a grace period.

    - Note that every single query now needs `WHERE deleted_at IS NULL` and forgetting it once is a data leak. I will mitigate it by using an [SQL `VIEW`](https://medium.com/learning-sql/from-a-to-sql-a-comprehensive-overview-of-views-dbcc97548080)

    - Unique constraints also need to become partial indexes (`WHERE deleted_at IS NULL`) or a soft deleted row blocks reuse.

    - For app users specifically, `auth0_subject` should not be reused by different user IDs. When a user's account is restored within the grace period, they should regain their existing data and roles. This has security reasons: a suspended user should return suspended, and audit trails for a single user should only be tied to a single account.

### [Content containers](https://github.com/szeyoong-low/canary/wiki/Organise-content-into-reports) and mounting

- They hold no more than one chart, prose, and dataset each, all of which move as a unit.

- They hold non-nullable pointers to their constituent blocks, which can be modified independently or changed (though I won't support both in the forseeable future). Non-nullability gives us a single source of truth on soft/hard deletions (querying the tables).

- They may be mounted at zero or one positions in a report. I think it's more sensible for containers and their constituents content blocks to be non-reusable. If they are to be used in another container or mounted in another position or report (or if an unmounted countainer from someone's personal collection is to be mounted), a deep copy will be made.

- If you own a report, you own all the content containers within (including soft deleted ones). If you want your ownership to survive hard deletion, you must save it to your own collection.

> TODO: Support saving a snapshot or reference to your personal collection.

- A content mount has the following states:

    | `report_id` | `position` | State |
    |---|---|---|
    | Non-null | Non-null | Mounted at a unique position (unique constraint `DEFERRABLE INITIALLY DEFERRED`) |
    | Non-null | Null (treated as `DISTINCT`) | Unmounted (in report's recycling bin, the container's `deleted_at` must be non-null as it determines retention period. This must be neforced by a trigger later on) |

    - Deferring the unique constraint tolerates mid-transaction duplicates. The cost is that it cannot back a foreign key and is not usable as an index for planning. The former is not a concern for now, but the latter may make queries inefficient.

    - I will reorder by rewriting the whole list in one transaction. Realistically, a report should have no more than 100 containers, which makes this a fast operation. Fractional indexing is an overkill that only pays off when lists are large and there ae many concurrent reorderers, and require the overhead of a rebalancing routine (migrating later is just a type widening). It is also natural for the frontend to make call a `PUT` with with an array of container IDs.

### UUIDs shared by frontend and backend
I will encode report UUIDs in frontend URLs (e.g. `/reports/<uuid>`), so that:

- Reports are bookmarkable and shareable via URL

- Browser navigation buttons and deep linking work out of the box

- Decouple the granularity of frontend URLs and backend endpoints
    - One frontend URL can display charts from multiple backend calls
    - The AI agent can resolve one prompt into multiple backend tool calls

There are two ways to achieve these nice properties:
- Report title namespaced by the creator's username (favoured by code repositories like GitHub and publishing sites like Substack and Behance)
- Report UUID (favoured by document editors like Overleaf, Microsoft Word, and Google Docs)

The latter is the only acceptable one if we are to make reports private by design while allowing collaboration and public reports. Imagine bots being created to scrape our site for telltale titles like `/reports/us-treasury-department/bond-repurchase-impact-projections` or `/reports/citadel-llc/situational-awareness-due-diligence`.

Report titles are not unique as I don't want to manage namespaces. Global ones will lead to the same outcome as titles in URLs, and local ones aren't desirable for now as I want reports to be fully transferrable between owners (though of course, this will change when I support organisation namespaces. Even then, an organisation-wide namespace isn't a great idea as titles of confidential reports can be probed by repeatedly trying to create reports).

Why UUIDs? Because sequential IDs leak how many reports exist and invite enumeration.

Though users have a display name, I will identify them by their UUIDs and display it on their profiles.

- I will use the term "display name" instead of "username" throughout the app. Since I track it independently of my auth provider and allow user to change it freely, it will drift from the username they use to log in to Auth0 (if password auth is used). I will not enforce display name uniqueness as I want it to be the name that appears in masthead, so this should be their full legal name. Some names are common, just look at LinkedIn and the [ORCID ID project](https://orcid.org/).

Content containers and their constituent blocks will also get UUIDs as their primary keys instead of bigints. While they are internal for now, allowing them to be exposed will give me flexibility when I support concurrency. For example, I can allow the frontend to poll the backend for the latest container mounts and fetch what is missing. I changed my mind on this after the production database went live but before any content support was added. As such, I will forgo a full expand-contract migration, revert to the version before content was introduced, and re-do the corrected migrations.

### PostgreSQL as database engine
My lecturer, the amazing [Peter McBrien](https://www.doc.ic.ac.uk/~pjm/), is a diehard fan of Postgres as it is most faithful to the ANSI SQL standard. Postgres is [incredibly versatile](https://www.youtube.com/watch?v=TdondBmyNXc) and [robust in production](https://www.prisma.io/dataguide/postgresql/benefits-of-postgresql).

> TODO: Look into alternatives

### Relational Database Service as database server
| | [RDS](https://aws.amazon.com/rds/postgresql/pricing/?pg=pr&loc=3) | [Aurora](https://aws.amazon.com/rds/aurora/pricing/) |
|---|---|---|
| Provisioning | On-demand  | Serverless scale-to-zero (fast scaling) |
| Availability | Single-AZ  | Multi-AZ (3 read instances) |
| Compute | $0.018/hour provisioned (db.t4g.micro) | $0.14/ACU hour used (billed per-second) |
| Storage | $0.133 per GB-month, min. 20 GiB (General Purpose SSD (gp3)) | $0.10 per GB-month (standard) |
| I/O | free below 3,000 IOPS and 125 MB/s throughput | $0.20 per 1 million requests |
| Backups | Free up to 100% of provisioned capacity | Free up to 100% of provisioned capacity |

While Aurora's serverless scale-to-zero is alluring, I'm worried about slow database starts ([usually 15s](https://aws.amazon.com/blogs/database/introducing-scaling-to-0-capacity-with-amazon-aurora-serverless-v2/), can be [up to 30s](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraApp userGuide/aurora-serverless-v2-auto-pause.html) if inactive for 1 day) that damage first impressions of my app.

With RDS, I can [stop my database](https://docs.aws.amazon.com/AmazonRDS/latest/App userGuide/USER_StopInstance.html) in the wee hours of the morning using an EventBridge CRON job.

### Alternative considered: database container instance
Surprisingly, it doesn't save me a lot to run a container! [Fargate](https://aws.amazon.com/fargate/pricing/) costs $0.04656/vCPU hour and $0.00511/RAM GB hour to run. Taking the cheapest configuration (.25vCPU/512MiB) gets me roughly $0.014/hour. Since the container runs on serverless infrastructure, it must have a mounted storage volume to provide permanent storage. A [single-AZ Elastic Filesystem deployment costs](https://aws.amazon.com/efs/pricing/) $0.176/GB-Month (Standard) with a minimum billable file size of 128 KiB for storage and $0.03/$0.07/GB for elastic throughput reads/writes.

However, a containerised instance has an advantage of much faster startup and teardown (RDS takes ~10 minutes).

In the early stages of my project, I would prefer to have a full-dress rehearsal with RDS to avoid surprises with RDS-specific features in production. Once this phase of works is over, I will re-table this for deliberation.

### Alternative considered: Neon and Supabase
I've laid out my reasons in [Manage AWS and Cloudflare with Terraform](https://github.com/szeyoong-low/canary/wiki/Manage-AWS-and-Cloudflare-with-Terraform). Moreover, they just don't offer first-class support for infrastucture-as-code: Neon "endorses" a [one-man community provider](https://registry.terraform.io/providers/kislerdm/neon/latest/docs/resources/database) (I can't tell whether it is comprehensive), while the Supabase provider is just for [functions-as-a-service](https://registry.terraform.io/providers/supabase/supabase/latest/docs). There's no way I'm going back to console click-ops.

### No need for connection proxying
Given the volume of traffic I'm expecting, [connection pool exhaustion](https://howtech.substack.com/p/connection-pool-exhaustion-the-silent) is not a serious concern. Paying for the insanely expensive [RDS proxy](https://aws.amazon.com/rds/proxy/pricing/) is wholely unnecessary.

### Support CRUD operations through the existing backend
Coupling CRUD functionality with the agent is not ideal as it should be able to scale them separately. The CRUD endpoints will be accessed much more frequently than the agent and require a completely different set of dependencies. However, I've decided to take the path of least resistance for now.

#### Alternative considered: A separate container
To be properly decoupled from the current backend, it needs:

- Its own task definition and service, and use path-based routing to different target groups in the load balancer. This doubles my compute costs as I need to spin up another Fargate instance.
- Its own security group. The backend's security group may only reach this one, which is the only one that may reach the database. This increases the chance of teething issues (especially opaque access problems with no clear error message).
- Double work to set up auth middleware. In the early stages of development, this is a hassle.

Nonetheless, the option of spinning out the current backend is always there as the CRUD and agent endpoints are separated into different FastAPI routers.

#### Alternative considered: Lambda functions for each endpoint
Testing Lambdas locally is not as difficult as I imagined, as the SAM CLI can [spin up a HTTP server](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/using-sam-cli-local-start-lambda.html). Deployment is quite straightforward if I configure Lambdas in my Terraform module and use my CI/CD pipeline to zip and upload code in my repository (as well as the dependencies as a layer when the lockfile changes). The Lambdas will be organised as endpoints of an API gateway behind the load balancer. This API gateway needs a route table entry so that it can be called from the backend. Lambdas can be [attached to my VPC](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html#configuration-vpc-attaching) so that they can access the database.

My main concern is the shared authentication middleware. I want to minimise code duplication with the backend supporting the agent and set up DevOps tooling to deploy it separately as a layer shared by all Lambdas. I would rather focus on the user-facing functionality and complexity of the database until I have a working MVP. Once the shape of the auth workflow is clear, I decide on how to cleanly decouple the two halves of my backend.

Note (not relevant, will place in public subnet): A [private API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-private-apis.html) costs a lot of money as it requires a PrivateLink Interface Endpoint.

#### Database code with live with the backend
The backend is responsible for all communications with the database, including running migrations and seed scripts.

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

### Logging
Every database write command should be logged by the backend.

### Admin console
> TODO: Since the database is in a private subnet, it is necessary to have a console.

### Optimistic locking to guard concurrent edits
> This will be rolled out later

[Optimistic locking](https://www.ibm.com/docs/en/db2/12.1.x?topic=overview-optimistic-locking) over "last write wins", as the latter is silent data loss for the loser. For the UX, I can just prompt the user to reload before retrying.

Optimistic locking assumes conflicts are rare and thus does not require writers to acquire a lock. It only rejects writes if the read data changed in the meantime. Postgres exposes a hidden `xmin` system column on every row that changes on each update. `SELECT xmin, * FROM ...` then `WHERE xmin = ?` gives me optimistic locking with no migration. I'd happily take this though it's Postgres-specific and is only 32-bit (not expecting an insane volume of concurrent changes to a particular container).

The server hands the client an [`ETag`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/ETag) when it reads an object, and the client must return this in a [`If-Match`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/If-Match) header when writing. This is compared against the current version and writes only go through if they match.

### Migrations
#### Run at container startup
RDS sits in private subnets with no internet route and HCP Terraform runs remotely. Neither Terraform nor a GitHub Actions runner can reach the database, so migrations must execute from something inside the VPC. Claude suggested two options:

- Migrate at container startup (the image's `ENTRYPOINT` runs `alembic upgrade head` before staring FastAPI)

- One-off ECS task (same image, command overridden to `alembic upgrade head`, run via aws ecs run-task before the service rolls onto the new revision)

The second option is preferrable as it runs exactly once, its failure is unambiguous, and it gets its own log stream. However, given that my deployment process is a single terraform `apply` with `wait_for_steady_state = true`, it is awkward to slot in a migration task. I will need to split into two targeted applies or a `terraform_data` + local-exec shelling out to the AWS CLI on the HCP runner.

To make the first option more robust, I will:

- Use a Postgres advisory lock in `env.py` to serialise migrations by concurrent task launches.

- Write [expand/contract migrations](https://medium.com/@jasminfluri/expand-and-contract-method-for-database-changes-414d236f236f) that add columns before code uses them and stop using them before dropping. Setting `minimum_healthy_percent = 100` means old and new tasks serve simultaneously during every deploy so old code will run against the new schema briefly.

More leniency is needed for health checks as migrations take time. A failed migration becomes a crashloop that the circuit breaker rolls back.

#### Auto-generate DDL
Since I'm quite new to the nuances of SQL DDL and migrations, I will declare my tables as SQLAlchemy Core Table objects in a MetaData and rely on autogeneration for a first pass.

However, I don't like that Alembic migrations are expressed in SQLAlchemy's commands instead of raw SQL (as is the case for [Prisma](https://www.prisma.io/docs/orm/migrations/how-migrations-work)). Reading raw SQL DDL gives me more peace of mind, but running the offline SQL dump (`uv run alembic upgrade base:head --sql`) will allow me to review the SQL beforehand.

Some things are [not picked up](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) by auto generation, so I'll need to add them by hand with SQLAlchemy's DDL or raw SQL if they are unexpressable with the same (e.g. views), and write the corresponding downgrade.

An advantage of using SQLAlchemy's DDL is that it will automatically generate the corresponding `downgrade` operations. Writing raw SQL means having to keep a shadow file with the inverse of every command.

Another advantage is that the MetaData provides a complete view of the entire database schema and makes drift detection (schema vs migrations) simple with `alembic check`. The solution is to write a schema file in raw SQL, spin up the compose Postgres in CI, run `alembic upgrade head`, `pg_dump --schema-only --no-owner`, and diff against it.

#### Directory structure
```
backend
    src/db/ — the database as it currently is: engine, session, schema, repositories.
    migrations/ — operations on it: change history, seed data.
    seed/
```

### Roles and privileges
Migrations will be run as database owner, but the backend will run with a dedicated Postgres role whose privileges are (by default) zero-based. It won't be the table owner, so it can't `ALTER`, `DROP`, or `TRUNCATE` or `DELETE` anything, and can't create objects. Every future migration adding an object must grant on it explicitly.

| Objects | `SELECT` | `INSERT` | `UPDATE` | `DELETE` | Significance |
|---|---|---|---|---|---|
| Soft-deletable base tables + content_mount | ✓ | ✓ | ✓ | ✗ | Soft-delete-only is enforced, hard delete purges only done by owner|
| Live views | ✓ | ✓ | ✓ | ✗ | Admins/owners need to be provided access to deleted items. Just as a convenience tool for read-safety |
| Privilege ledgers | ✓ | ✓ | ✗ | ✗ | |
| `platform_role`, `report_role` | ✓ | ✗ | ✗ | ✗ | Only seeded by owner |

### Repository layer
I will abstract away database operations with a [repository layer](https://hosseinnejati.medium.com/understanding-the-dal-and-repository-layer-building-on-data-access-patterns-a68e4655c288). Application code will see Pydantic models, not `Row`s, so that database entries are typed and decoupled from the full database schema.

## References
- GOD TIER Docker explainer: [Docker Best Practices: Choosing Between RUN, CMD, and ENTRYPOINT](https://www.docker.com/blog/docker-best-practices-choosing-between-run-cmd-and-entrypoint/)

- [Why should you choose Postgres as your first Database?](https://medium.com/@destrex271/why-should-you-choose-postgres-as-your-first-database-17ece86988ab) (p.s. this guy is a gem on today's Internet: thoughtful sharings that are human-written for sure)

<!-- ## Object stores for user-generated content
While Cloudflare's R2 offers [more competitive pricing](https://github.com/szeyoong-low/canary/wiki/Edge-delivery-of-static-content), I will go with S3 for tighter integration with my AWS-hosted backend (e.g. Gateway Endpoints). There are no [egress fees](https://aws.amazon.com/s3/pricing/) as the destination is an AWS resource in the same region (though there are [VPC egress fees](https://github.com/szeyoong-low/canary/wiki/Proactive-cost-management)).

S3 is a [regional resource](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/regional-services.html), so it is external to my VPC. I will access it through a [Gateway Endpoint](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html), which is free, [unlike an Interface Endpoint](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html#types-of-vpc-endpoints-for-s3). It allows access to in-region resources through AWS's network without going through an Internet or NAT Gateway, though it still uses the S3 instance's public IP address.

Of course, S3 instances should block all public access and have a bucket policy scoped to my backend. For now, I'll make the backend the proxy for accessing user-generated content, but in the future I will consider using [presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html) (note that this is internet egress).

The Python backend will use the AWS SDK to connect to [databases](https://docs.aws.amazon.com/boto3/latest/reference/services/rds.html) and [object stores](https://docs.aws.amazon.com/boto3/latest/reference/services/s3.html).

As for lifecycle management, I will use [Standard](https://aws.amazon.com/s3/pricing/). Intelligent Tiering costs money, and Infrequent Access has a minimum storage period of 30 days. -->