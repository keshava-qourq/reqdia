# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Load the existing synthetic dataset v0.1 (FHIR R4 bundles and ExplanationOfBenefit claims) into one internal event table, normalize codes, deduplicate cross-source events, and enforce the as-of data-access layer hiding the diagnosis code and post-cutoff events.

Assumptions surfaced: dataset v0.1 (5,006 patients, seed 42) consumed as-is, generator not rebuilt; datastore choice (Postgres or DuckDB) left to engineering, pgvector retrieval implies Postgres; load/throughput testing out of scope, criteria here are functional not performance.

**Related:** US-001, US-002, US-003, US-004, US-005

### EPIC-002 · approved · source: planning:EPIC-002

Demo-only login separating patient and clinician views, a clinician-sent expiring/logged invite, patient persona selection, and the synthetic-data safety banner on every screen.

Assumptions surfaced: no payments, billing or subscriptions; no external identity provider, demo login only; full three-role RBAC with an admin role and a general append-only audit log are out of scope, so only patient/clinician views are separated and only invite-link access is logged; encryption in transit/at rest and FHIR Consent records are designed-in for a future real-data phase but not exercised here; session security is stated as checkable outcomes, not mechanisms.

**Related:** US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

The patient-facing experience: a merged timeline with source tags and one-click drill in grade-8 language, a bounded ~10-minute symptom intake saved as a FHIR QuestionnaireResponse, and a visit-prep sheet that never shows a diagnosis or risk score.

Assumptions surfaced: exact screen layout and individual intake question wording are implementation details filled in during build; the patient-copy banned-phrase rulebook is also an implementation detail; patient share-via-link/QR of the case is out of scope for this version.

**Related:** US-010, US-011, US-012

### EPIC-004 · approved · source: planning:EPIC-004

The scoring layers: ASAS referral/SPARTAN points condition pack, a calibrated LightGBM model with SHAP evidence, the four risk tiers with safety wording, the Insufficient-history state, and a Redis-backed background queue for scoring and extraction.

Assumptions surfaced: single axSpA condition pack for this version, stub second condition out of scope; rheumatologist advisor sign-off on signal map/persona summaries/wording is a project dependency, not a software deliverable, and not on the critical path; ML stack is LightGBM with scikit-learn calibration and SHAP; thresholds set on a validation split and frozen before test scoring; load/concurrency testing of the queue is out of scope.

**Related:** US-013, US-014, US-015, US-016, US-017

### EPIC-005 · approved · source: planning:EPIC-005

The LLM layer, used only to read text and write explanations and never to set the score: cited finding extraction, local pgvector evidence retrieval, a citation-verified clinician summary, and the full explainability contract on every flag.

Assumptions surfaced: the LLM is a hosted frontier model (e.g. Anthropic Claude) needing an API key (placeholder such as <your-api-key>) and receives synthetic data only; pgvector-based local embeddings imply the Postgres option of the datastore choice.

**Related:** US-018, US-019, US-020, US-021

### EPIC-006 · approved · source: planning:EPIC-006

The clinician review surface: a worklist sorted by risk tier, a one-page case summary with one-click drill-through, and decision capture (agree/disagree with reason) stored with the model version. Risk tier and score appear only on the clinician side.

Out of scope for this version and therefore not drafted here: referral packet export with a rheumatologist handoff view, workup-outcome capture and automatic re-score.

**Related:** US-022, US-023, US-024
<!-- sdlc:auto:end narrative -->
