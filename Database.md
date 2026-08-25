A per-PR Postgres container in the same ECS cluster costs roughly nothing and gives you true DB isolation. You lose RDS-specific behaviour (backups, parameter groups, IAM auth) and need seed data — worth it only if the shared DB starts hurting.

[JSON blob](https://www.reddit.com/r/learnprogramming/comments/1qgro6h/design_decision_postgres_json_fields_vs_s3_app/)
EventBridge CRUD status


- Production database sizing, backups, and whether you want Aurora Serverless v2 (it can scale to zero now, but check the current cold-start behaviour before relying on it) are separate decisions for later

AWS SDK