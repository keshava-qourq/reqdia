<!-- sdlc:auto:start adr -->
# ADR-0004: Use AWS for Cloud

Status: Accepted  
Date: 2026-12-24

## Context and Problem Statement

Which Cloud technology does the project use? Decided in architecture v1.

## Considered Options

- AWS
- GCP
- Azure

## Decision Outcome

Chosen option: AWS, because Approved stack: AWS. One small always-on account runs the investor/advisor demo: containers (ECS Fargate) for the FastAPI app, worker and the React build, managed PostgreSQL (RDS) for the event table and app state, and S3 for exported files. Synthetic-only data means no special healthcare compliance tier is required of the host this phase.

## Consequences

Keeps a two-to-three-person team's operations in one account; HA, monitoring and multi-tenant isolation are deferred per the accepted-risk NFRs.
<!-- sdlc:auto:end adr -->