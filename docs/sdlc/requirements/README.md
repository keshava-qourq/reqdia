# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECHSTACK · approved · source: requirements:technology_stack

Product owner approved an exact technology stack for the PoC: FastAPI backend, AWS cloud, PostgreSQL 16, React 19 frontend. Design must not substitute these.

- Backend: FastAPI 0.115 -- keeps the ASAS/SPARTAN rules, LightGBM+SHAP model, and LLM extraction/citation work in one Python codebase with no cross-language boundary that could leak the hidden diagnosis; structured typing matches the LLM's structured-output contract.
- Cloud: AWS -- one small always-on deployment for investor/clinical-advisor demos; covers container hosting, managed Postgres (RDS), and object storage in one account for a 2-3 person team; no special healthcare compliance tier required since this phase is synthetic-only.
- Database: PostgreSQL 16 -- holds live app state (roles, expiring share links, clinician decisions, workup outcomes, append-only audit log) plus the flattened event table; supports concurrent read/write (vs DuckDB's single-writer analytics focus); carries pgvector so evidence retrieval sits beside the events it must cite.
- Frontend: React 19 -- one responsive web app for both patient (timeline, 10-min intake, visit-prep) and clinician (worklist, case summary, referral export, demo replay); built as React+TypeScript per the Next.js/TypeScript assumption (Next.js is a React framework).

### REQ-SERVICES · approved · source: requirements:services

Product owner approved the exact set of runtime services for the PoC, each with its reason for inclusion and required environment variables.

- AI provider: Anthropic (Claude), SaaS, env ANTHROPIC_API_KEY -- extracts cited findings and writes clinician/patient copy, never sets the score; structured-output fits the citation contract; only synthetic data is sent.
- Vector store: pgvector (in PostgreSQL), known -- stores note/report sentence embeddings beside the events table so retrieval and the citation verifier share one source of truth.
- Embeddings: local on-server model, known -- small per-patient corpus makes an on-server model sufficient, avoiding a second outside vendor or extra API key.
- Queue: Redis (as queue), container redis:7-alpine -- runs batch LLM extraction (5,006 patients) and auto re-score jobs in the background so the under-60-second demo path stays responsive.
- File storage: Amazon S3, SaaS, env AWS_ACCESS_KEY_ID/AWS_SECRET_ACCESS_KEY/AWS_REGION/S3_BUCKET -- durable storage and hand-off link for referral packets (PDF+FHIR) and exportable audit log.
- Email: SMTP server, SaaS, env SMTP_HOST/SMTP_PORT/SMTP_USER/SMTP_PASSWORD -- sends clinician-invite and case-share link emails; sufficient for a demo PoC without a paid delivery vendor.
Full API key/env list: ANTHROPIC_API_KEY, AWS_ACCESS_KEY_ID, AWS_REGION, AWS_SECRET_ACCESS_KEY, REDIS_URL, S3_BUCKET, SMTP_HOST, SMTP_PASSWORD, SMTP_PORT, SMTP_USER (use placeholders such as <your-api-key> for any actual secret value, never a real-looking credential).

### REQ-SCOPE · approved · source: requirements:scope

Defines what the PoC builds versus what is explicitly deferred, including the industry context: this is a synthetic-only axSpA clinical decision-support demo under the FDA non-device CDS exemption, not a production clinical or compliance system.

In scope (capabilities): load synthetic FHIR records/claims into one event timeline; clinician expiring/logged invite + patient persona pick; symptom intake saved as FHIR QuestionnaireResponse; unified timeline with source tags and one-click drill, grade-8 language; patient visit-prep sheet (no diagnosis, no score); ASAS/SPARTAN rules as unit-tested condition pack; calibrated ML risk model with SHAP evidence; LLM extraction of cited findings; cited clinician summary with verifier; risk tiers with safety wording; evidence-for/against and leading alternative on every flag; 'Insufficient history' state; as-of layer hiding diagnosis code and post-cutoff events; clinician worklist by risk tier; one-page case summary with drill-through; clinician decision capture; synthetic-data banner on every screen; demo login separating patient/clinician views; Claude for extraction/summaries (synthetic only); local embeddings + pgvector retrieval; Redis-backed background queue; demo-only login, no external identity provider, no payments.
Out of scope (not designed or built): real/live EHR and payer connectors (SMART on FHIR, payer Patient Access APIs -- S-5); patient document/photo upload with extraction (D-7); wearables signals; any diagnosis, treatment/ordering/scheduling/billing output; multi-condition differential beyond axSpA vs non-specific back pain; referral packet export (PDF+FHIR) with rheumatologist handoff view; workup-outcome capture that re-scores and updates patient view; automatic re-score on new data; patient share via expiring link/QR; demo replay comparing actual vs would-have-happened with lead time; evaluation dashboard (lead time, sensitivity, PPV, calibration); per-journey reproducible evaluation report; append-only exportable audit log of every access/output; full role-based access across patient/clinician/admin; condition-pack interface for a stub second condition; email notifications for invites/updates; encryption in transit/at rest and secrets vaulting; FHIR Consent records per source/share; multi-tenant data isolation; observability/monitoring/high availability; CI/CD pipeline; subgroup fairness governance; model/prompt version governance for reproducibility of past outputs; SOC 2/HITRUST posture.

### REQ-SIGNIN · approved · source: requirements:functional:sign-in-access

Covers demo authentication, invite issuance, persona selection, and the mandatory synthetic-data banner.

- Demo sign-in with separate patient/clinician views: role-scoped account sees only its own screens; patient-role cannot reach worklist, case summary, or any risk score.
- Clinician sends an expiring invite: unique time-limited link; opening within expiry logs access with timestamp; expired link refused, no intake possible.
- Patient opens invite and picks a persona: offered six scripted synthetic personas (Marcus, Priya, Hannah, Maya, Luis, Dana); chosen persona's records become the active session case.
- Synthetic-data banner on every screen: 'Synthetic data -- not for clinical use' shown everywhere; identifiers stay clearly synthetic (e.g. synth- prefixed IDs).

### REQ-INGESTION · approved · source: requirements:functional:data-ingestion

Covers loading synthetic FHIR records and claims into one event table, code normalization, deduplication, and the as-of access layer that protects scoring integrity.

- Load synthetic FHIR records: supported R4 resource types parsed into event rows (patient, time, type, code system/code, value/unit, EHR source tag, source reference); unsupported types skipped and noted in a load report.
- Load synthetic claims: ExplanationOfBenefit claims onto the same event table, linked by patient/encounter ID and date, keeping provider specialty and place of service, tagged as claim source.
- Normalize codes to one concept model: ICD-10/SNOMED/LOINC/RxNorm/CPT mapped to a shared concept model, recording original code + normalized concept; unmappable items flagged unmapped but kept.
- Deduplicate record and claim events: same real-world visit shown once with both sources cited; genuinely distinct events remain separate.
- As-of data-access layer: single function all scoring reads must use; excludes axSpA diagnosis code and any event on/after the evaluation cutoff, so the same patient scored as of two dates reflects only data available by each date.

### REQ-TIMELINE-INTAKE · approved · source: requirements:functional:patient-timeline-intake

Covers the patient-facing unified timeline, the bounded symptom intake, and the visit-prep sheet, all kept diagnosis-free and at grade-8 reading level.

- Unified patient timeline: merges records, claims and intake, each event tagged Record / Insurance claim / You told us; one-click drill into source detail.
- Symptom intake questionnaire: bounded, fixed question set (inflammatory-back-pain items, NSAID response, family history, body map, onset age), one topic at a time with 'why we ask' guidance, each answer saved before the next; stored as a FHIR QuestionnaireResponse linked to the patient.
- Patient visit-prep sheet: plain-language summary with patterns worth raising and suggested clinician questions; shows no risk tier, no risk score, names no likely disease.

### REQ-RISK-ENGINE · approved · source: requirements:functional:risk-engine

Covers the three scoring layers (rules, ML model, tier mapping), the insufficient-history safeguard, and the background job queue that runs scoring asynchronously.

- ASAS/SPARTAN rules condition pack: transparent, versioned, unit-tested; outputs criteria met/unmet/unknown; age-dependent criteria reported unknown (not assumed met) when onset age is missing.
- Calibrated ML risk model with evidence: calibrated gradient-boosted model on longitudinal event-table features read through the as-of layer; returns calibrated probability; emits SHAP-derived evidence items each tied to source events.
- Risk tiers with safety wording: Insufficient history / Low / Moderate / High; a rules hit raises a patient only to Moderate, never straight to High; HLA-B27 positive alone never sufficient for High; negative HLA-B27 or normal CRP worded 'lowers the likelihood', never 'rules out'.
- Insufficient-history state: patients with <~2 years reachable history and no completed intake, or missing onset age/symptom pattern, shown as Insufficient history (never Low); lists exactly what to collect and suggested workup.
- Background job queue: Redis-backed queue runs LLM extraction and scoring in the background; completed intake enqueues a scoring job whose tier is recorded against the case; failed jobs recorded and retryable without corrupting prior results.

**Related:** REQ-INGESTION

### REQ-EVIDENCE-SUMMARY · approved · source: requirements:functional:evidence-summary

Covers LLM-based finding extraction, local evidence retrieval, the citation-verified clinician summary, and the full explainability contract required on every flag.

- LLM extraction of cited findings: hosted LLM reads synthetic notes/imaging reports, extracts findings each keeping a pointer to its exact source sentence/character span; each finding enters the event table with a derived source tag and confidence score.
- Local evidence retrieval: on-server embeddings stored in pgvector; retrieval restricted to the patient's pre-cutoff events through the as-of layer.
- Cited clinician summary with verifier: LLM writes the summary only from retrieved evidence, every sentence citing one or more event IDs; verifier rejects any sentence lacking a valid citation to an existing pre-cutoff event; LLM never sets or alters the risk score.
- Full explainability contract per flag: top evidence for, top evidence against, leading alternative when one fits, criteria met/unmet/unknown, what is missing, model and data versions; flag is hidden if any element is absent; look-alike personas (e.g. Hannah, Dana) name the alternative and list counter-evidence.

**Related:** REQ-RISK-ENGINE

### REQ-CLINICIAN-REVIEW · approved · source: requirements:functional:clinician-review

Covers the clinician worklist, the one-page case summary with drill-through, and decision capture for later tuning.

- Worklist sorted by risk tier: clinician's scored cases sorted by tier, filterable by tier; once an invited patient completes intake and scoring finishes, the case appears in the inviting clinician's worklist with a one-line reason and reachable-history amount, opening in one click.
- One-page case summary with drill-through: shows risk tier, top cited evidence for/against, leading alternative, ASAS/SPARTAN criteria met/unmet/unknown, missing-evidence prompts, suggested workup; any evidence item opens its source event in the timeline in one click; tier and score appear only on the clinician side.
- Clinician decision capture: clinician records agree/disagree plus free-text reason; decision saved together with the model version associated with the case for later tuning.

**Related:** REQ-RISK-ENGINE, REQ-EVIDENCE-SUMMARY

### NFR-001 · approved · source: requirements:nfr:NFR-001

[security] Sessions stay within one role's views and must be re-authenticated after expiry or sign-out; stored passwords are hash-only.

A signed-in user stays within one role's views; when the session expires or the user signs out, they must sign in again before continuing. Any stored account password can be inspected in storage and is held only as a hash, never in clear text.

**Related:** REQ-SIGNIN

### NFR-002 · approved · source: requirements:nfr:NFR-002

[security] Clinician invite links are unique, time-limited, and every valid opening is logged.

A clinician invite is a unique, time-limited link: after its expiry time it is refused and no intake can be started; every opening of a valid link is recorded against that invite with a timestamp.

**Related:** REQ-SIGNIN

### NFR-003 · approved · source: requirements:nfr:NFR-003

[privacy] Risk tier and score, worklist, and case summary are clinician-only; no patient screen ever shows them.

The risk tier and risk score, the worklist, and the case summary are visible only to clinician-role users; a patient-role user can never reach them or any clinician-only view, and no patient screen shows a tier, a score, or a named likely disease.

**Related:** REQ-RISK-ENGINE, REQ-CLINICIAN-REVIEW

### NFR-004 · approved · source: requirements:nfr:NFR-004

[privacy] The whole app runs on synthetic data only; no real PHI anywhere, and only synthetic text reaches the hosted LLM.

The app runs entirely on synthetic data: identifiers stay clearly synthetic such as synth- prefixed IDs, no real PHI is present on any screen, and only synthetic text is ever sent to the hosted LLM service.

**Related:** REQ-SIGNIN, REQ-SERVICES

### NFR-005 · approved · source: requirements:nfr:NFR-005

[compliance] FDA non-device CDS exemption: patient-facing copy must stay informational and never assert a diagnosis.

Patient-facing generated copy organizes and explains the patient's own data and suggests questions, but never asserts that the patient likely has a disease; a banned-phrase check rejects any such text before it is displayed, keeping the patient side informational under the FDA non-device CDS exemption. Note: this is a traceability flag for a human reviewer to confirm, not legal advice.

**Related:** REQ-TIMELINE-INTAKE

### NFR-006 · approved · source: requirements:nfr:NFR-006

[accessibility] All patient-facing text must read at grade 8 or lower.

All patient-facing text, including the timeline and the visit-prep sheet, reads at grade 8 or lower when its reading level is measured. Target: Grade 8 reading level or lower.

**Related:** REQ-TIMELINE-INTAKE

### NFR-007 · approved · source: requirements:nfr:NFR-007

[usability] The symptom intake should be completable in about ten minutes.

The symptom intake is a bounded, fixed set of questions presented one topic at a time and designed so a patient can complete it in about ten minutes. Target: About 10 minutes.

**Related:** REQ-TIMELINE-INTAKE

### NFR-008 · approved · source: requirements:nfr:NFR-008

[performance] The live demo path from ingest to case summary must stay under 60 seconds per patient.

Slow work such as batch LLM extraction and re-scoring runs on a background queue so the worklist and timeline stay responsive, keeping the live demo path from ingest to case summary under 60 seconds per patient. Target: Under 60 seconds per patient, ingest to summary.

**Related:** REQ-RISK-ENGINE

### NFR-009 · approved · source: requirements:nfr:NFR-009

[maintainability] Model training/scoring and the per-journey evaluation report must be reproducible from a fixed seed (42).

With the fixed random seed, training the model and scoring a patient produce the same score across runs, and the per-journey evaluation output can be regenerated reproducibly. Target: Reproducible from fixed seed (42).

**Related:** REQ-RISK-ENGINE

### NFR-010 · approved · source: requirements:nfr:NFR-010

[maintainability] Every scoring read must go through the single as-of data-access function; enforced by a failing test if bypassed.

Every event read used for scoring must pass through the single as-of data-access function, which hides the axSpA diagnosis code and any event on or after the cutoff; the test suite fails if any feature or query reads events directly, so the hidden diagnosis or future events can never leak into a score.

**Related:** REQ-INGESTION, REQ-RISK-ENGINE

### NFR-011 · approved · source: requirements:nfr:NFR-011

[compatibility] One responsive codebase serves both the mobile patient experience and the web clinician experience.

A single responsive web app serves both the patient experience (used on mobile: timeline, intake, visit-prep) and the clinician experience (used on the web: worklist, case summary) from one codebase.

**Related:** REQ-TECHSTACK

### NFR-012 · approved · source: requirements:nfr:NFR-012

[security] (Accepted risk) No encryption-in-transit/at-rest or secrets vaulting is exercised in this synthetic-only phase.

Encryption in transit and at rest and secrets vaulting are designed-in for the future real-data phase but are not exercised in this synthetic-only proof of concept.

**Related:** REQ-SCOPE

### NFR-013 · approved · source: requirements:nfr:NFR-013

[privacy] (Accepted risk) No multi-tenant data isolation across clinics/organizations is built this version.

Multi-tenant data isolation across clinics and organizations is out of scope for this version and is not built.

**Related:** REQ-SCOPE

### NFR-014 · approved · source: requirements:nfr:NFR-014

[availability] (Accepted risk) No observability, monitoring, or high availability for the hosted demo deployment.

Observability, monitoring and high availability for the hosted deployment are out of scope; one small always-on deployment runs the demo without these guarantees.

**Related:** REQ-SCOPE

### NFR-015 · approved · source: requirements:nfr:NFR-015

[performance] (Accepted risk) No load or throughput testing is performed, including queue concurrency.

Load and throughput testing -- how fast or how many records load at once, and queue concurrency -- is explicitly out of scope, so the apps are not load-tested for concurrent users or large volumes.

**Related:** REQ-SCOPE

### NFR-016 · approved · source: requirements:nfr:NFR-016

[compliance] (Accepted risk) SOC 2 / HITRUST posture is a non-goal for this phase; design intended not to block it later.

A production security and compliance posture toward SOC 2 or HITRUST is a non-goal for this phase, though the design is intended not to block it later. Note: this is a traceability flag for a human reviewer to confirm, not legal advice.

**Related:** REQ-SCOPE

### NFR-017 · approved · source: requirements:nfr:NFR-017

[security] (Accepted risk) No admin role or general append-only audit log this version; only invite-link access is logged.

Full role-based access including an admin role and a general append-only audit log of every read and write are out of scope for this version; only the patient and clinician views are separated and only invite-link access is logged.

**Related:** REQ-SIGNIN, REQ-SCOPE

### NFR-018 · approved · source: requirements:nfr:NFR-018

[compliance] (Accepted risk) No subgroup fairness governance across sex, age, and race is built this version.

Subgroup fairness governance across sex, age and race is out of scope for this version and is not built.

**Related:** REQ-SCOPE
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-24

**Capabilities in scope:** Load synthetic FHIR records and claims into one event timeline, Clinician sends expiring, logged invite; patient picks a synthetic persona, Patient symptom intake saved as FHIR QuestionnaireResponse, Unified timeline with source tags and one-click drill, grade-8 language, Patient visit-prep sheet — no diagnosis, no risk score (clinician-only), ASAS referral and SPARTAN points rules as a unit-tested condition pack, Calibrated gradient-boosted ML risk model with SHAP evidence items, LLM extraction of cited findings from notes and imaging reports, Cited clinician summary with verifier rejecting uncited sentences, Risk tiers with safety wording (rules raise to Moderate not High), Evidence-for, evidence-against and leading alternative on every flag, 'Insufficient history' state with missing-evidence prompts and workup, As-of layer hiding the diagnosis code and post-cutoff events, Clinician worklist sorted by risk tier, One-page clinician case summary with drill-through, Clinician decision capture (agree / disagree / reason), 'Synthetic data — not for clinical use' banner on every screen, Demo login separating patient and clinician views, Anthropic Claude for note extraction and cited summaries (synthetic only), Local on-server embeddings with pgvector for evidence retrieval, Redis-backed background job queue for extraction and scoring, Demo-only login, no external identity provider, no payments

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | You confirmed a Python/FastAPI backend, and it is the right call: the risk engine's three layers -- ASAS/SPARTAN rules, the LightGBM model with SHAP, and the LLM extraction and cited-summary step -- are all Python work, so keeping the API in the same language means the as-of data-access layer, the citation verifier and the evaluation report live beside the code that uses them, with no cross-language boundary to leak the hidden diagnosis across. Its structured request/response typing also matches the structured-output contract you need from the LLM. |
| cloud | AWS | You need one small, always-available deployment to run the live demo for investors and a clinical advisor; the PRD calls for exactly that. AWS covers every piece this build uses -- a container for the FastAPI app and React build, managed PostgreSQL (RDS) for the event table and audit log, and object storage for the exported referral packets -- in one account, which keeps a two-to-three-person team's operations in one place. Nothing here needs real PHI handling, so no special healthcare compliance tier is required of the host for this synthetic-only phase. |
| database | PostgreSQL | The datastore was left to engineering (Postgres or DuckDB). Postgres fits better because this is more than analytics: it holds live app state -- roles (patient/clinician/admin), expiring share links, clinician decisions, workup outcomes, and an append-only audit log of every read and write -- beside the flattened event table the timeline, rules and model read. It handles that concurrent read/write workload where DuckDB targets single-writer analytics, and it carries pgvector so LLM evidence retrieval sits with the events it must cite. |
| frontend | React | The confirmed plan is one responsive web app serving both the patient (timeline, 10-minute intake, visit-prep sheet) and the clinician (worklist, one-page case summary, referral export, demo replay). The assumption named Next.js/TypeScript; Next.js is a React framework, so this platform builds that as React with TypeScript. React gives you the rich, clickable timeline and drill-into-any-evidence-item interaction the summary screens depend on, from a single codebase that covers both audiences. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Synthetic Data Ingestion & As-Of Event Timeline

Load the existing synthetic dataset v0.1 (FHIR R4 bundles and ExplanationOfBenefit claims) into one internal event table, normalize codes, deduplicate cross-source events, and enforce the as-of data-access layer that hides the axSpA diagnosis code and post-cutoff events from the engine. Assumptions to surface: the existing dataset v0.1 (5,006 patients, seed 42) is consumed as-is — regenerating or extending the synthetic data generator is not in this build; the datastore is Postgres or DuckDB at engineering's discretion (pgvector-based retrieval implies the Postgres option); load/throughput testing (how fast or how many records load at once) is out of scope, so criteria here are functional, not performance.

### US-001: Load synthetic FHIR R4 records into the event table

**Priority:** critical

> As a data engineer, I want load the synthetic FHIR R4 resources from dataset v0.1 (Patient, Encounter, Condition, Observation, MedicationRequest, Procedure, DiagnosticReport, DocumentReference) into one internal event table, so that all record-sourced events share a single source of truth for the timeline, rules and model.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | the dataset v0.1 FHIR R4 NDJSON files | the loader runs | the supported resource types are parsed into event rows with zero schema errors |
| AC-002 | a loaded event | I inspect it | it carries patient_id, event_time, event_type, code system/code, value and unit where present, source_type of ehr, and a source_ref back to the originating FHIR resource |
| AC-003 | a resource type outside the supported set | the loader encounters it | it is skipped and recorded in a load report rather than aborting the whole load |

### US-002: Load synthetic claims (ExplanationOfBenefit) into the event table

**Priority:** critical

> As a data engineer, I want load the synthetic CARIN Blue Button ExplanationOfBenefit claims into the same event table, so that claims-sourced events sit on the same timeline as records.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | the dataset v0.1 claim NDJSON | the loader runs | each claim event is linked to the correct patient and encounter by ID and date |
| AC-005 | a loaded claim event | I inspect it | its source_type is claim and provider specialty and place of service are retained where present |

### US-003: Normalize codes to a common concept model

**Priority:** high

> As a data engineer, I want map coded items (ICD-10, SNOMED, LOINC, RxNorm, CPT) onto a common concept model, so that rules and features reference one shared vocabulary.

| ID | Given | When | Then |
|---|---|---|---|
| AC-006 | loaded coded events | normalization runs | each mapped item records both its original code and its normalized concept |
| AC-007 | a coded item that cannot be mapped | normalization runs | it is flagged unmapped and retained rather than dropped |

### US-004: Deduplicate events appearing in both records and claims

**Priority:** high

> As a data engineer, I want deduplicate events that appear in both the record and the claim feed, so that one real-world visit shows once on the timeline with all its sources.

| ID | Given | When | Then |
|---|---|---|---|
| AC-008 | the same visit present in both a record and a claim | deduplication runs | it appears once on the timeline with both sources cited |
| AC-009 | two events that are not the same real-world event | deduplication runs | they remain as separate timeline events |

### US-005: Enforce the as-of data-access layer hiding the diagnosis code and post-cutoff events

**Priority:** critical

> As a risk-engine developer, I want a single as-of data-access function that the engine must use, which excludes the axSpA diagnosis code and any event dated on or after the evaluation cutoff, so that the engine can never leak the hidden diagnosis or future events into a score.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | a scoring request with an as-of date | the engine reads data | no event dated on or after that date and no axSpA diagnosis-code event is returned |
| AC-011 | any feature or query that reads events directly instead of through the as-of layer | the test suite runs | a test fails |
| AC-012 | the same patient scored as of two different dates | scoring runs | each score reflects only the data available on or before its own as-of date |

## EPIC-002: Demo Access, Invitations & Synthetic-Data Safety

Demo-only login that separates the patient view from the clinician view, a clinician-sent expiring and logged invite, patient persona selection, and the 'Synthetic data — not for clinical use' banner on every screen. Assumptions to surface: no payments, billing or subscriptions; no external identity provider — demo login only; a full three-role RBAC with an admin role and a general append-only audit log are out of scope for this version, so only the patient and clinician views are separated and only invite-link access is logged on the invite itself; encryption in transit/at rest and FHIR Consent records are designed-in for the future real-data phase but not exercised here. Session security is stated as checkable outcomes, not mechanisms.

### US-006: Demo login separating patient and clinician views

**Priority:** critical

> As a demo user, I want sign in with a demo account tied to either the patient or the clinician role and see only that role's views, so that the two sides of the product stay cleanly separated in the demo.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | a patient-role account | I sign in | I see patient views only and cannot reach clinician-only views such as the worklist, the case summary or any risk score |
| AC-014 | a clinician-role account | I sign in | I see the clinician views |
| AC-015 | I am signed in | my session expires or I sign out | I must sign in again before I can continue |
| AC-016 | any stored account password (set with a placeholder such as <set-at-first-login>) | it is inspected in storage | it is held only as a hash and never in clear text |

### US-007: Clinician sends an expiring, logged invite

**Priority:** high

> As a clinician, I want create an expiring invite link for a patient, so that the patient can enter the flow through a trusted, time-limited link.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | a signed-in clinician | they create an invite | the system generates a unique link with an expiry time |
| AC-018 | an invite link that has passed its expiry | it is opened | access is refused and no intake can be started |
| AC-019 | a valid invite link | it is opened | the access is recorded against that invite with a timestamp |

### US-008: Patient opens the invite and picks a synthetic persona

**Priority:** high

> As a patient in the demo, I want open a valid invite and choose one of the six scripted synthetic personas, so that the demo proceeds using that persona's synthetic records.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | a valid, unexpired invite | the patient opens it | they are offered the six scripted personas (Marcus, Priya, Hannah, Maya, Luis, Dana) |
| AC-021 | the patient selects a persona | they proceed | that persona's synthetic records become the active case for the session |

### US-009: Synthetic-data banner on every screen

**Priority:** high

> As a any user, I want see a clear 'Synthetic data — not for clinical use' banner on every screen, so that no one mistakes the demo for a clinical tool.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | any screen in the app, patient or clinician | it renders | the banner 'Synthetic data — not for clinical use' is visible |
| AC-023 | patient and record identifiers on screen | they are displayed | they remain clearly synthetic (for example synth- prefixed IDs) and no real PHI is present |

## EPIC-003: Patient Timeline, Symptom Intake & Visit-Prep

The patient-facing experience: a merged timeline with source tags and one-click drill in grade-8 language, a bounded ~10-minute symptom intake saved as a FHIR QuestionnaireResponse, and a visit-prep sheet of suggested questions that never shows a diagnosis or a risk score. Assumptions to surface: exact screen layout and the individual intake question wording are implementation details filled in during build; the patient-copy 'banned-phrase' rulebook is also an implementation detail; patient share-via-link/QR of the case is out of scope for this version.

### US-010: Unified patient timeline with source tags and one-click drill

**Priority:** high

> As a patient, I want see my records, claims and intake merged into one timeline tagged by source, so that I can see my whole health story and what is connected or missing in one place.

| ID | Given | When | Then |
|---|---|---|---|
| AC-024 | a patient case | the timeline renders | each event is tagged Record, Insurance claim, or You told us |
| AC-025 | any timeline event | the patient selects it | its source detail opens in one click |
| AC-026 | the patient-facing timeline text | its reading level is measured | it is grade 8 or lower |

### US-011: Patient symptom intake saved as a FHIR QuestionnaireResponse

**Priority:** high

> As a patient, I want complete a short symptom intake covering inflammatory-back-pain questions, NSAID response, family history, a body map and onset age, so that the details the record rarely holds are captured for my visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | the intake | the patient completes it | it captures inflammatory-back-pain questions, NSAID response, family history, a body map and onset age as a bounded, fixed set of questions designed to take about ten minutes |
| AC-028 | the patient submits the intake | it is saved | it is stored as a FHIR QuestionnaireResponse linked to the patient |
| AC-029 | the intake presented one topic at a time with 'why we ask' guidance | the patient moves forward | each answer is saved before the next topic is shown |

### US-012: Patient visit-prep sheet with suggested questions and no diagnosis or risk score

**Priority:** critical

> As a patient, I want a plain-language visit-prep sheet with patterns worth raising and suggested questions, so that I can have a more productive conversation with my clinician without being told what disease I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-030 | a completed intake and timeline | the visit-prep sheet renders | it shows a plain-language summary at grade 8 or lower, patterns worth raising, and suggested questions |
| AC-031 | the visit-prep sheet | it renders | it shows no risk tier, no risk score and names no likely disease or diagnosis |
| AC-032 | patient-facing generated copy | it is checked against the banned-phrase rules | any text asserting that the patient likely has a disease is rejected before display |

## EPIC-004: Risk Engine — Condition-Pack Rules, ML Model & Tiers

The scoring layers: ASAS referral and SPARTAN points as a transparent, unit-tested condition pack; a calibrated LightGBM model with SHAP-derived evidence items; the four risk tiers with their safety wording; the Insufficient-history state; and a Redis-backed background queue that runs scoring (and extraction) jobs. Assumptions to surface: for this version there is a single axSpA condition pack — loading a stub second condition to prove pluggability is out of scope; recruiting a rheumatologist advisor to sign off the signal map, persona summaries and wording is a project dependency, not a software deliverable, and is not on the critical path; the ML stack is LightGBM with scikit-learn calibration and SHAP; thresholds are set on a validation split and frozen before test scoring; load/concurrency testing of the queue is out of scope.

### US-013: ASAS referral and SPARTAN points rules as a unit-tested condition pack

**Priority:** critical

> As a risk-engine developer, I want encode the ASAS referral criteria and the SPARTAN points as a transparent, versioned, unit-tested condition pack, so that there is a trusted, reproducible rules baseline that outputs what is met, unmet and unknown.

| ID | Given | When | Then |
|---|---|---|---|
| AC-033 | hand-built test cases | the rules run | they reproduce the published ASAS referral and SPARTAN points outcomes |
| AC-034 | a scored patient | the rules evaluate | they output criteria met, criteria unmet, and criteria unknown because the data is missing |
| AC-035 | onset age is required and comes from the intake | onset age is unknown | the age-dependent criteria are reported unknown rather than assumed met |

### US-014: Calibrated gradient-boosted ML risk model with SHAP evidence items

**Priority:** critical

> As a risk-engine developer, I want a calibrated LightGBM model on longitudinal event-table features that emits SHAP-derived evidence items, so that the model finds patterns the rules miss while every contribution stays explainable and sourced.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | longitudinal features built from the event table through the as-of layer | the model scores a patient | it returns a calibrated probability |
| AC-037 | a model score | explanations are produced | SHAP-derived contributors are emitted as discrete evidence items, each tied to source events |
| AC-038 | a fixed random seed | the model is trained and a patient is scored | the score is reproducible across runs |

### US-015: Risk tiers with safety wording

**Priority:** critical

> As a clinician, I want scores mapped to Insufficient history, Low, Moderate or High with built-in safety rules on wording, so that the tool never overstates certainty or lets a single test rule the condition in or out.

| ID | Given | When | Then |
|---|---|---|---|
| AC-039 | scoring output | a tier is assigned | it is one of Insufficient history, Low, Moderate or High |
| AC-040 | the rules are met but the ML score is not High | the tier is set | a rules hit can raise the patient only to Moderate, never straight to High |
| AC-041 | a negative HLA-B27 or a normal CRP | it appears in the summary | it is worded 'lowers the likelihood' and never 'rules out' |
| AC-042 | an HLA-B27 positive result on its own | the tier is set | it is not sufficient by itself for a High tier |

### US-016: Insufficient-history state with missing-evidence prompts and suggested workup

**Priority:** high

> As a clinician, I want patients with too little reachable data shown as Insufficient history with what to collect, so that a thin record is never mistaken for low risk.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | a patient with less than about two years of reachable history and no completed intake, or missing key facts such as onset age or symptom pattern | they are scored | the tier is Insufficient history and never Low |
| AC-044 | the Insufficient-history state | it is shown to the clinician | it lists exactly what to collect and the suggested workup |

### US-017: Background job queue for extraction and scoring

**Priority:** medium

> As a platform engineer, I want a Redis-backed background job queue that runs LLM extraction and model scoring asynchronously, so that long-running work does not block the request and the case gets a tier when its data is ready.

| ID | Given | When | Then |
|---|---|---|---|
| AC-045 | a case whose intake has just completed | a scoring job is enqueued | it runs in the background and the resulting tier is recorded against the case |
| AC-046 | an extraction or scoring job that fails | it is processed | the failure is recorded and the job can be retried without corrupting prior results |

## EPIC-005: LLM Evidence Extraction & Cited Clinician Summary

The LLM layer, used only to read text and write explanations and never to set the score: extract cited findings from synthetic notes and imaging reports, retrieve evidence with local pgvector embeddings, write a clinician summary whose every sentence is citation-checked, and ship each flag with the full explainability contract (evidence for, evidence against, leading alternative). Assumptions to surface: the LLM is a hosted frontier model (e.g. Anthropic Claude) that needs an API key (placeholder such as <your-api-key>) and receives synthetic data only; pgvector-based local embeddings imply the Postgres option of the datastore choice.

### US-018: LLM extraction of cited findings from notes and imaging reports

**Priority:** high

> As a risk-engine developer, I want use a hosted frontier LLM to extract findings from synthetic clinical notes and imaging reports, each tied to its exact source sentence, so that text-only clues like morning stiffness or sacroiliitis become structured, sourced events.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | a synthetic clinical note or imaging report | the LLM extracts findings | each extracted finding keeps a pointer to the exact source sentence or character span |
| AC-048 | extraction runs | a finding is produced | it enters the event table with source_type derived and a confidence score |
| AC-049 | the hosted LLM service configured with an API key placeholder such as <your-api-key> | it is called | it receives only synthetic data |

### US-019: Local embeddings with pgvector for evidence retrieval

**Priority:** medium

> As a risk-engine developer, I want generate local on-server embeddings stored in pgvector to retrieve relevant evidence for a summary, so that the summary is built from the patient's own pre-cutoff events.

| ID | Given | When | Then |
|---|---|---|---|
| AC-050 | the event corpus | embeddings are generated | they are stored locally using pgvector for retrieval |
| AC-051 | a summary generation request | evidence is retrieved | the retrieved events are restricted to that patient's pre-cutoff records through the as-of layer |

### US-020: Cited clinician summary with a verifier that rejects uncited sentences

**Priority:** critical

> As a clinician, I want a summary where every sentence is backed by a real source event and uncited sentences are rejected, so that I can trust that nothing in the summary is invented.

| ID | Given | When | Then |
|---|---|---|---|
| AC-052 | retrieved evidence | the LLM writes the clinician summary | every sentence cites one or more event IDs |
| AC-053 | a summary sentence with no valid citation to an existing pre-cutoff event | the verifier runs | that sentence is rejected and not shown |
| AC-054 | the summary is generated | it is produced | the LLM does not set or alter the risk score |

### US-021: Evidence-for, evidence-against and leading alternative on every flag

**Priority:** critical

> As a clinician, I want every flag to carry its full explainability contract including both sides and the leading alternative, so that I can independently review the basis for the flag and trust it to say 'looks like it, probably isn't'.

| ID | Given | When | Then |
|---|---|---|---|
| AC-055 | a flag | it is shown | it carries the top evidence for, the top evidence against, the leading alternative when one fits, criteria met/unmet/unknown, what is missing, and the model and data versions |
| AC-056 | any one of those contract elements is absent | the flag is rendered | the flag is not shown at all |
| AC-057 | a look-alike persona such as Hannah (osteitis condensans ilii) or Dana (fibromyalgia) | the case is summarized | the summary names the alternative and lists the counter-evidence |

## EPIC-006: Clinician Worklist, Case Summary & Decision Capture

The clinician review surface: a worklist sorted by risk tier where invited cases land after scoring, a one-page case summary with one-click drill-through to the timeline, and decision capture (agree/disagree with a reason) stored with the model version. The risk tier and score appear only on the clinician side. Out of scope for this version and therefore not drafted here: referral packet export with a rheumatologist handoff view, workup-outcome capture and automatic re-score.

### US-022: Clinician worklist sorted by risk tier

**Priority:** high

> As a clinician, I want a worklist of my cases sorted by risk tier, so that I see the patients who most need attention first.

| ID | Given | When | Then |
|---|---|---|---|
| AC-058 | cases scored for a clinician | the worklist renders | cases are sorted by risk tier |
| AC-059 | an invite whose patient has completed the intake and whose scoring has finished | the worklist updates | the case appears in the inviting clinician's worklist with a one-line reason and how much history is reachable |
| AC-060 | the worklist | the clinician filters by tier | only cases in that tier are shown, and opening a case takes one click |

### US-023: One-page clinician case summary with drill-through

**Priority:** critical

> As a clinician, I want a one-page case summary I can read quickly and drill into, so that I can decide whether to act within a short visit.

| ID | Given | When | Then |
|---|---|---|---|
| AC-061 | a case | the summary opens | one page shows the risk tier, top cited evidence for and against, the leading alternative, the ASAS/SPARTAN criteria met/unmet/unknown, the missing-evidence prompts and the suggested workup |
| AC-062 | any evidence item on the summary | the clinician selects it | its source event opens in the timeline in one click |
| AC-063 | the risk tier and score | they are displayed | they appear only on the clinician side and never on any patient screen |

### US-024: Clinician decision capture (agree / disagree / reason)

**Priority:** high

> As a clinician, I want record whether I agree or disagree with the flag and give a reason, so that my judgement is captured alongside the case for later tuning.

| ID | Given | When | Then |
|---|---|---|---|
| AC-064 | a case summary | the clinician records a decision | they can choose agree or disagree and enter a free-text reason |
| AC-065 | a recorded decision | it is saved | it is stored together with the model version associated with the case |
<!-- sdlc:auto:end epics -->
