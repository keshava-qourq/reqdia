<!-- sdlc:auto:start adr -->
# ADR-0003: Use PostgreSQL for Database

Status: Accepted  
Date: 2026-12-24

## Context and Problem Statement

Which Database technology does the project use? Decided in architecture v1.

## Considered Options

- PostgreSQL
- DuckDB
- MySQL

## Decision Outcome

Chosen option: PostgreSQL, because Approved stack: PostgreSQL 16. Holds live app state (roles, expiring invites, decisions, cases) beside the flattened event table the timeline, rules and model read, and carries pgvector so LLM evidence retrieval sits with the events it must cite. Handles the concurrent read/write workload DuckDB's single-writer analytics focus does not.

## Consequences

One datastore for state, events and vectors avoids a separate search/vector service; pgvector keeps retrieval and the citation verifier against one source of truth.
<!-- sdlc:auto:end adr -->