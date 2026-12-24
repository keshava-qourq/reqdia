<!-- sdlc:auto:start adr -->
# ADR-0002: Use FastAPI for Backend

Status: Accepted  
Date: 2026-12-24

## Context and Problem Statement

Which Backend technology does the project use? Decided in architecture v1.

## Considered Options

- FastAPI
- Django REST Framework
- Flask

## Decision Outcome

Chosen option: FastAPI, because Approved stack: FastAPI 0.115. Keeps the risk engine's three Python layers (ASAS/SPARTAN rules, LightGBM+SHAP, Claude extraction and cited summary) in one language beside the as-of data-access layer and citation verifier, with no cross-language boundary that could leak the hidden diagnosis. Its typed request/response models match the structured-output contract the LLM must honor.

## Consequences

Pydantic typing enforces the citation/structured-output contract; async endpoints keep the demo path responsive while heavy work moves to the Redis worker.
<!-- sdlc:auto:end adr -->