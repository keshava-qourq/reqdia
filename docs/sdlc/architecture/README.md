# Architecture

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Overview

### ARCH-001 · approved · source: architecture:summary

REQDIA is a synthetic-only PoC 'Diagnostic Odyssey Copilot' for axSpA, pairing a patient timeline/intake/visit-prep experience with a clinician worklist/case-summary/decision experience.

Single responsive React 19 web app; FastAPI 0.115 backend loads FHIR R4 + ExplanationOfBenefit bundles (dataset v0.1) into one internal event table, normalizes/deduplicates codes, and enforces a single as-of data-access layer hiding the axSpA diagnosis code and post-cutoff events. Three-layer risk engine (ASAS/SPARTAN rules, calibrated LightGBM + SHAP, Anthropic Claude for cited text only, never the score) runs on a Redis-backed background queue. Local pgvector embeddings drive evidence retrieval; a verifier rejects uncited summary sentences. PostgreSQL 16 holds app state, events and vectors. Deploys on AWS as containers with RDS and S3. Only synthetic data is used in this phase: no PHI handling, no production security/HA posture exercised. Status: approved, version 1.

### ARCH-002 · approved · source: architecture:component:web

Single responsive SPA (React 19/Next.js/TypeScript) serves both patient and clinician experiences.

Patient: timeline, intake, visit-prep (no score shown). Clinician: worklist, one-page case summary with drill-through, decision capture. Displays a 'Synthetic data — not for clinical use' banner on every screen. Reads API base URL from NEXT_PUBLIC_API_BASE_URL.

### ARCH-003 · approved · source: architecture:component:api

FastAPI 0.115 REST backend handling auth, invites, persona selection, intake, read models, decisions and job enqueue.

Opaque-token server-side sessions with role gating (patient vs clinician); invites; persona selection; intake capture; timeline/visit-prep/worklist/summary read models; decision capture; job enqueue. Keeps clinician-only risk tier/score off patient surfaces.

### ARCH-004 · approved · source: architecture:component:ingestion

Ingestion & As-Of Layer loads and normalizes FHIR/claims data and exposes the single as-of read function.

Loads supported FHIR R4 resources and ExplanationOfBenefit claims into the event table, normalizes codes onto a shared concept model, deduplicates record/claim events, writes a load report, and exposes the single as-of data-access function that all scoring reads must use.

### ARCH-005 · approved · source: architecture:component:risk_engine

Risk Engine computes ASAS/SPARTAN rule status and a calibrated LightGBM risk tier with SHAP evidence.

Rules condition pack returns met/unmet/unknown; calibrated LightGBM model produces probability/tier with SHAP evidence items; tier mapping applies safety wording and Insufficient-history logic. Reads only through the as-of layer.

### ARCH-006 · approved · source: architecture:component:llm

LLM Evidence & Summary service extracts cited findings and writes clinician summaries and patient visit-prep copy, never touching the score.

Extracts cited findings from synthetic notes/imaging reports, generates local embeddings into pgvector, retrieves pre-cutoff evidence, writes the clinician summary and patient visit-prep copy, runs the citation verifier and patient banned-phrase check. Uses Anthropic Claude for text only.

### ARCH-007 · approved · source: architecture:component:worker

Background Worker runs batch LLM extraction and model scoring off the request path via the Redis queue.

Python RQ worker (FastAPI 0.115 codebase) consumes the Redis queue, records resulting tiers against cases, and records/retries failures without corrupting prior results.

### ARCH-008 · approved · source: architecture:component:db

PostgreSQL 16 with pgvector is the single source of truth for app state, events, scores, summaries and embeddings.

Holds app state (users, sessions, invites, cases, decisions), the flattened event table, QuestionnaireResponses, scores and summaries, and sentence embeddings via pgvector, serving timeline, rules, model and retrieval reads.

### ARCH-009 · approved · source: architecture:component:redis

Redis 7 backs the background job queue for extraction and scoring.

redis:7-alpine; keeps the demo path and worklist responsive by moving extraction/scoring work off the request path.

### ARCH-010 · approved · source: architecture:component:s3_smtp

S3 provides durable storage for export files; SMTP sends clinician invite emails.

S3: durable storage for generated export files and hand-off links, approved for future referral-packet and audit-log export. SMTP: sends the clinician's expiring invite link to the patient.

### ARCH-011 · approved · source: architecture:critical_path:signin

Demo sign-in enforces role separation between patient and clinician tokens.

A demo user signs in; the API verifies the password hash, issues an opaque session token returned in the response body, and gates subsequent calls by role. Patient-role tokens can never reach clinician-only read models (worklist, summary, tier/score).

### ARCH-012 · approved · source: architecture:critical_path:ingestion_asof

Ingestion loads and normalizes data; a single as-of function enforces diagnosis/cutoff hiding for all scoring reads.

The loader parses supported FHIR R4 and ExplanationOfBenefit NDJSON into event rows, normalizes codes, deduplicates cross-source events, and writes a load report. All later scoring reads pass through the single as-of function that excludes the axSpA diagnosis code and on/after-cutoff events.

### ARCH-013 · approved · source: architecture:critical_path:intake_to_tier

Completed intake triggers background scoring that produces a tier on the clinician's worklist.

A completed intake is saved as a FHIR QuestionnaireResponse and a scoring job is enqueued. The worker runs rules + the calibrated LightGBM model through the as-of layer, applies tier safety wording and Insufficient-history logic, and records the tier against the case. The case then lands on the inviting clinician's worklist.

### ARCH-014 · approved · source: architecture:critical_path:cited_summary

Cited clinician summaries are generated via LLM extraction and retrieval, then checked by a citation verifier.

The LLM extracts cited findings, retrieves pre-cutoff evidence via pgvector, and writes a clinician summary where each sentence cites event IDs. The verifier drops any sentence without a valid citation to an existing pre-cutoff event. The LLM never changes the score.

### ARCH-015 · approved · source: architecture:critical_path:case_summary_decision

Clinicians review a one-page case summary and record a traceable agree/disagree decision.

The clinician opens a one-page case summary showing tier, cited evidence for/against, leading alternative, ASAS/SPARTAN criteria, missing-evidence prompts and suggested workup; drills any item to its timeline event; and records agree/disagree with a reason stored with the model version.

### ARCH-016 · approved · source: architecture:entities

Data model covers identity/session/invite state, the flattened clinical event table, scoring/evidence/summary records, and job tracking.

Entities: users, sessions, invites, invite_accesses, personas, cases, events, event_sources, event_embeddings, questionnaire_responses, scores, rule_results, evidence_items, summaries, summary_sentences, summary_citations, flags, decisions, jobs, load_reports. Events carry normalized_concept/unmapped flags and is_axspa_dx for as-of filtering; scores carry model_version/data_version/insufficient_reason; summary_sentences link to summary_citations for the verifier; flags capture evidence_for/against, leading_alternative, missing_evidence and completeness; jobs track type/status/retries/error for the worker.

### ARCH-017 · approved · source: architecture:endpoints

REST surface covers auth, invites, case lifecycle, patient timeline/intake/visit-prep, clinician worklist/summary/score/decision, and admin ingestion.

POST /auth/login (sign-in, returns opaque token in body); POST /auth/logout (revoke session); POST /invites (clinician creates time-limited invite); GET /invites/{token} (open invite, refused if expired, records access, returns persona choices); POST /cases (patient selects persona via valid invite, creates active case); GET /cases/{id}/timeline (merged timeline with source tags, grade-8 language); GET /cases/{id}/events/{eventId} (source detail); POST /cases/{id}/intake (submits intake as FHIR QuestionnaireResponse, enqueues scoring job); GET /cases/{id}/visit-prep (plain-language sheet, never shows tier/score/named disease); GET /worklist (clinician's scored cases by risk tier, filterable, reason + reachable history per row); GET /cases/{id}/summary (one-page case summary; incomplete flags omitted); GET /cases/{id}/score (clinician-only scoring status/result); POST /cases/{id}/decision (agree/disagree + reason, stored with model version); POST /admin/ingest (runs dataset v0.1 loader, returns load report).

### ARCH-018 · approved · source: architecture:deployment_nodes

AWS deployment topology: containerized frontend, API and worker on ECS Fargate, managed Postgres/Redis, S3, and two external SaaS dependencies.

frontend-host: Next.js build on ECS Fargate (or S3 static site). api-service: FastAPI container on ECS Fargate, own origin. worker-service: Python RQ worker container on ECS Fargate. postgres: Amazon RDS for PostgreSQL 16 with pgvector. redis: redis:7-alpine container on ECS Fargate. object-storage: Amazon S3 bucket for exports. anthropic: Anthropic Claude API, external SaaS, synthetic text only. smtp: external SaaS for invite emails.

### ARCH-019 · approved · source: architecture:tech:frontend

React 19 (Next.js/TypeScript) chosen over Angular/Vue for the single patient+clinician codebase.

One responsive codebase serves both patient (mobile timeline, intake, visit-prep) and clinician (worklist, one-page summary with drill-through) audiences; React's component model fits the clickable timeline and drill-into-evidence interaction. Reads API base URL from NEXT_PUBLIC_API_BASE_URL.

### ARCH-020 · approved · source: architecture:tech:backend

FastAPI 0.115 chosen over Django REST Framework/Flask to keep the risk engine's three Python layers and the as-of/citation-verifier logic in one language.

No cross-language boundary that could leak the hidden diagnosis; typed request/response models match the structured-output contract the LLM must honor.

### ARCH-021 · approved · source: architecture:tech:database

PostgreSQL 16 chosen over DuckDB/MySQL to hold app state and the event table together with pgvector for retrieval.

Holds live app state (roles, expiring invites, decisions, cases) beside the flattened event table the timeline, rules and model read; pgvector keeps LLM evidence retrieval with the events it must cite. Handles the concurrent read/write workload DuckDB's single-writer analytics focus does not.

### ARCH-022 · approved · source: architecture:tech:cloud

AWS chosen over GCP/Azure for a small always-on demo account.

Containers (ECS Fargate) for the FastAPI app, worker and React build; managed PostgreSQL (RDS) for the event table and app state; S3 for exported files. Synthetic-only data means no special healthcare compliance tier is required of the host in this phase.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start building-blocks -->
## Building Block View

| ID | Name | Technology | Responsibility | Depends on |
|---|---|---|---|---|
| web | Web App (patient + clinician) | React 19 (Next.js, TypeScript) | Single responsive SPA: patient timeline, intake, visit-prep (no score); clinician worklist, one-page case summary with drill-through, decision capture. Shows the 'Synthetic data — not for clinical use' banner on every screen and reads the API base URL from NEXT_PUBLIC_API_BASE_URL. | api |
| api | API Backend | FastAPI 0.115 (Python) | REST API, opaque-token server-side sessions and role gating (patient vs clinician), invites, persona selection, intake capture, timeline/visit-prep/worklist/summary read models, decision capture, and job enqueue. Keeps clinician-only risk tier/score off patient surfaces. | db, redis, smtp, ingestion, risk_engine, llm |
| ingestion | Ingestion & As-Of Layer | FastAPI 0.115 (Python module) | Loads supported FHIR R4 resources and ExplanationOfBenefit claims into the event table, normalizes codes onto a shared concept model, deduplicates record/claim events, writes a load report, and exposes the single as-of data-access function all scoring reads must use. | db |
| risk_engine | Risk Engine | FastAPI 0.115 (Python) with LightGBM, scikit-learn, SHAP | ASAS/SPARTAN rules condition pack (met/unmet/unknown), calibrated LightGBM model with SHAP evidence items, tier mapping with safety wording and Insufficient-history logic. Reads only through the as-of layer. | db, ingestion |
| llm | LLM Evidence & Summary | FastAPI 0.115 (Python) with Anthropic Claude and local embeddings | Extracts cited findings from synthetic notes/imaging reports, generates local embeddings into pgvector, retrieves pre-cutoff evidence, writes the clinician summary and patient visit-prep copy, and runs the citation verifier and patient banned-phrase check. Never sets or alters the score. | db, ingestion |
| worker | Background Worker | Python RQ worker (FastAPI 0.115 codebase) | Consumes the Redis queue to run batch LLM extraction and model scoring off the request path, records resulting tiers against cases, and records and retries failures without corrupting prior results. | db, redis, risk_engine, llm |
| db | PostgreSQL Database | PostgreSQL 16 with pgvector | Holds app state (users, sessions, invites, cases, decisions), the flattened event table, QuestionnaireResponses, scores and summaries, and sentence embeddings via pgvector — one source of truth for timeline, rules, model and retrieval. | — |
| redis | Redis Queue | Redis 7 (redis:7-alpine) | Backs the background job queue for extraction and scoring so the demo path and worklist stay responsive. | — |
| s3 | Object Storage | Amazon S3 | Durable storage for generated export files and their hand-off links (approved for the future referral-packet and audit-log export). | — |
| smtp | Email Sender | SMTP server | Sends the clinician's expiring invite link to the patient. | — |

```mermaid
graph TD
  c_web["Web App (patient + clinician)"]
  c_api["API Backend"]
  c_ingestion["Ingestion & As-Of Layer"]
  c_risk_engine["Risk Engine"]
  c_llm["LLM Evidence & Summary"]
  c_worker["Background Worker"]
  c_db["PostgreSQL Database"]
  c_redis["Redis Queue"]
  c_s3["Object Storage"]
  c_smtp["Email Sender"]
  c_web --> c_api
  c_api --> c_db
  c_api --> c_redis
  c_api --> c_smtp
  c_api --> c_ingestion
  c_api --> c_risk_engine
  c_api --> c_llm
  c_ingestion --> c_db
  c_risk_engine --> c_db
  c_risk_engine --> c_ingestion
  c_llm --> c_db
  c_llm --> c_ingestion
  c_worker --> c_db
  c_worker --> c_redis
  c_worker --> c_risk_engine
  c_worker --> c_llm
```
<!-- sdlc:auto:end building-blocks -->

<!-- sdlc:auto:start runtime -->
## Runtime View

### Demo sign-in with role separation

A demo user signs in; the API verifies the password hash, issues an opaque session token returned in the response body, and gates subsequent calls by role. Patient-role tokens can never reach clinician-only read models (worklist, summary, tier/score).

- **Components:** web, api, db
- **Modules:** auth, sessions, rbac
- **Key functions:** login(email: str, password: str), issue_session(user_id), require_role(token, role), logout(token)

```mermaid
sequenceDiagram
  participant U as Web
  participant A as API
  participant D as DB
  U->>A: POST /auth/login email, password
  A->>D: fetch user by email
  A->>A: verify password hash
  A->>D: insert session with expiry
  A-->>U: 200 token in body
  U->>A: GET /worklist Authorization Bearer token
  A->>A: require_role clinician - reject patient tokens
  A-->>U: 200 or 403
```

### Ingestion and as-of enforcement

The loader parses supported FHIR R4 and ExplanationOfBenefit NDJSON into event rows, normalizes codes, deduplicates cross-source events, and writes a load report. All later scoring reads pass through the single as-of function that excludes the axSpA diagnosis code and on/after-cutoff events.

- **Components:** ingestion, db
- **Modules:** loader, normalizer, deduper, asof
- **Key functions:** load_fhir(ndjson_path), load_claims(ndjson_path), normalize_concept(system, code), dedupe_events(patient_id), read_events_as_of(patient_id, as_of_date)

```mermaid
sequenceDiagram
  participant L as Ingestion
  participant D as DB
  L->>L: parse supported resources - skip unknown to load report
  L->>D: insert event rows with source_type and source_ref
  L->>L: normalize codes - flag unmapped
  L->>D: merge duplicate record and claim events
  Note over L,D: scoring later calls read_events_as_of only
  L->>D: read_events_as_of excludes axSpA dx and on or after cutoff
```

### Intake to tier (background scoring)

A completed intake is saved as a FHIR QuestionnaireResponse and a scoring job is enqueued. The worker runs rules + the calibrated LightGBM model through the as-of layer, applies tier safety wording and Insufficient-history logic, and records the tier against the case. The case then lands on the inviting clinician's worklist.

- **Components:** api, redis, worker, risk_engine, db
- **Modules:** intake, queue, rules, model, tiers
- **Key functions:** submit_intake(case_id, answers), enqueue_score(case_id), run_rules(patient_id, as_of_date), score_model(features), assign_tier(prob, rules, reachable_months)

```mermaid
sequenceDiagram
  participant A as API
  participant Q as Redis
  participant W as Worker
  participant R as RiskEngine
  participant D as DB
  A->>D: save QuestionnaireResponse
  A->>Q: enqueue score job for case
  A-->>A: return 202 - request not blocked
  W->>Q: pull score job
  W->>R: run_rules and score_model via as-of layer
  R->>R: assign_tier - rules raise only to Moderate
  W->>D: write score, tier, SHAP evidence items
  Note over W,D: failure recorded and retryable
```

### Cited summary with verifier

The LLM extracts cited findings, retrieves pre-cutoff evidence via pgvector, and writes a clinician summary where each sentence cites event IDs. The verifier drops any sentence without a valid citation to an existing pre-cutoff event, and the LLM never changes the score.

- **Components:** worker, llm, db
- **Modules:** extraction, retrieval, summarizer, verifier
- **Key functions:** extract_findings(note_text, event_id), embed_sentences(patient_id), retrieve_evidence(patient_id, as_of_date), write_cited_summary(evidence), verify_citations(sentences, patient_id, as_of_date)

```mermaid
sequenceDiagram
  participant W as Worker
  participant L as LLM
  participant D as DB
  W->>L: extract_findings on synthetic note
  L->>D: insert finding events with source span and confidence
  W->>L: retrieve_evidence via pgvector pre-cutoff only
  W->>L: write_cited_summary from retrieved evidence
  L->>L: verify_citations - drop uncited sentences
  W->>D: store verified summary sentences and citations
```

### Clinician case summary and decision

The clinician opens a one-page case summary showing tier, cited evidence for/against, leading alternative, ASAS/SPARTAN criteria, missing-evidence prompts and suggested workup; drills any item to its timeline event; and records agree/disagree with a reason stored with the model version.

- **Components:** web, api, db
- **Modules:** case_summary, flags, decision
- **Key functions:** get_case_summary(case_id), assert_flag_complete(flag), open_event(case_id, event_id), record_decision(case_id, choice, reason)

```mermaid
sequenceDiagram
  participant U as Web
  participant A as API
  participant D as DB
  U->>A: GET /cases/id/summary Bearer token clinician
  A->>D: load tier, evidence, criteria, missing prompts
  A->>A: assert_flag_complete - hide incomplete flags
  A-->>U: one-page summary
  U->>A: POST /cases/id/decision agree or disagree, reason
  A->>D: save decision with model version
```
<!-- sdlc:auto:end runtime -->

<!-- sdlc:auto:start deployment-view -->
## Deployment View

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

| Source | Target | Protocol |
|---|---|---|
| frontend-host | api-service | HTTPS (Authorization: Bearer) |
| api-service | postgres | TCP 5432 |
| api-service | redis | TCP 6379 |
| api-service | smtp | SMTP |
| worker-service | postgres | TCP 5432 |
| worker-service | redis | TCP 6379 |
| worker-service | anthropic | HTTPS |
| worker-service | object-storage | HTTPS |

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
<!-- sdlc:auto:end deployment-view -->

<!-- sdlc:auto:start decisions -->
## Architecture Decisions

| Layer | Choice | ADR |
|---|---|---|
| Frontend | React | [ADR-0001](adr/frontend.md) |
| Backend | FastAPI | [ADR-0002](adr/backend.md) |
| Database | PostgreSQL | [ADR-0003](adr/database.md) |
| Cloud | AWS | [ADR-0004](adr/cloud.md) |
<!-- sdlc:auto:end decisions -->

<!-- sdlc:auto:start links -->
## Related Documents

- [Data Model](data-model.md)
- [API Specification](api/openapi.yaml)
- [Architecture Decision Records](adr/README.md)
<!-- sdlc:auto:end links -->
