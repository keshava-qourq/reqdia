# Deployment Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start how-it-deploys -->
Pushes to `main` run `.github/workflows/deploy.yml`, which builds the API image (if there is a backend) and deploys the SPA to AWS Amplify. Commits touching only `docs/sdlc/**` don't deploy. Deployments can also be started from the platform's Deployment tab.
<!-- sdlc:auto:end how-it-deploys -->

<!-- sdlc:auto:start environments -->
| Name | Service | Runtime | Scaling | Environment |
|---|---|---|---|---|
| frontend-host | React 19 (Next.js) static/SSR build served from its own origin | Node container on ECS Fargate (or S3 static site) | single small task | dev |
| api-service | FastAPI 0.115 app on its own origin | Python container on ECS Fargate | single always-on task | dev |
| worker-service | Python RQ worker for extraction and scoring | Python container on ECS Fargate | single task | dev |
| postgres | Managed PostgreSQL 16 with pgvector (event table, app state, embeddings) | Amazon RDS for PostgreSQL 16 | single instance | dev |
| redis | Redis queue | redis:7-alpine container on ECS Fargate | single task | dev |
| object-storage | Amazon S3 bucket for exported files | Amazon S3 | managed | dev |
| anthropic | Anthropic Claude API (synthetic text only) | external SaaS | managed | dev |
| smtp | SMTP server for invite emails | external SaaS | managed | dev |
<!-- sdlc:auto:end environments -->

<!-- sdlc:auto:start live -->
_Not deployed yet._
<!-- sdlc:auto:end live -->

<!-- sdlc:auto:start topology -->
```mermaid
graph LR
  n_frontend_host["frontend-host<br/>React 19 (Next.js) static/SSR build served from its own origin"]
  n_api_service["api-service<br/>FastAPI 0.115 app on its own origin"]
  n_worker_service["worker-service<br/>Python RQ worker for extraction and scoring"]
  n_postgres["postgres<br/>Managed PostgreSQL 16 with pgvector (event table, app state, embeddings)"]
  n_redis["redis<br/>Redis queue"]
  n_object_storage["object-storage<br/>Amazon S3 bucket for exported files"]
  n_anthropic["anthropic<br/>Anthropic Claude API (synthetic text only)"]
  n_smtp["smtp<br/>SMTP server for invite emails"]
  n_frontend_host -->|"HTTPS (Authorization: Bearer)"| n_api_service
  n_api_service -->|"TCP 5432"| n_postgres
  n_api_service -->|"TCP 6379"| n_redis
  n_api_service -->|"SMTP"| n_smtp
  n_worker_service -->|"TCP 5432"| n_postgres
  n_worker_service -->|"TCP 6379"| n_redis
  n_worker_service -->|"HTTPS"| n_anthropic
  n_worker_service -->|"HTTPS"| n_object_storage
```
<!-- sdlc:auto:end topology -->
