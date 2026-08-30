## Context
- My app is currently completely stateless. It is no more than a wrapper for piped cURLs
- My vision is for users

## Authentication and Authorisation
Cognito
validate JWTs in FastAPI middleware (~30 lines with PyJWT + a cached JWKS fetch)

## User data mapping - Relational Database Service PostgreSQL
A per-PR Postgres container in the same ECS cluster costs roughly nothing and gives you true DB isolation. You lose RDS-specific behaviour (backups, parameter groups, IAM auth) and need seed data — worth it only if the shared DB starts hurting.

[JSON blob](https://www.reddit.com/r/learnprogramming/comments/1qgro6h/design_decision_postgres_json_fields_vs_s3_app/)
EventBridge CRUD status


- Production database sizing, backups, and whether you want Aurora Serverless v2 (it can scale to zero now, but check the current cold-start behaviour before relying on it) are separate decisions for later
TCP port 5432 for DB

AWS SDK

Implement API rate limiting

- Allow downloading charts and data, store them and only send it to the client on demand for exporting so as to not waste network bandwidth and client-side cache
- Organise into workbooks that can be shared. Charts are just building blocks. Cross between Jupyter notebook and chatbot
- Non-authenticated users can see sample charts on the landing page
- Users' charts are saved to a PostgreSQL database as JSON blobs
- Sidebar and personal homepage show past charts
- Support CRUD operations
- Retry loop
- Set up database for users, charts, and tables 
- Require users to sign in
- Implement API rate limiting

## User content - S3 buckets, data lifecycle manager, gateway VPC endpoint
Object stores

## In-memory caching - ElastiCache Redis
Use cases:
- 