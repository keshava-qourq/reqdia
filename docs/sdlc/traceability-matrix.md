# Traceability Matrix

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start legend -->
Built from recorded links, not written by a model: requirement key → plan item (`source_stable_key`) → development ticket (`stable_key`) → the ticket's test steps → the last live deployment that started after the work finished. **AC tests** counts the story's acceptance criteria that have a test case, and those whose test cases all passed in the latest finished E2E run. **Tests** counts the tests written for the story, and **Result** how many last passed, how many failed and when, as of this page's generation; the Documentation tab shows them live.
<!-- sdlc:auto:end legend -->

<!-- sdlc:auto:start matrix -->
| Requirement | Epic | Title | Plan items | Sprint | Design | Code | Commits | Ticket | Test step | Tests | Result | AC tests | Deployed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| US-001 | EPIC-001 | Load synthetic FHIR R4 records into the event table | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-002 | EPIC-001 | Load synthetic claims (ExplanationOfBenefit) into the event table | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-003 | EPIC-001 | Normalize codes to a common concept model | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-004 | EPIC-001 | Deduplicate events appearing in both records and claims | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-005 | EPIC-001 | Enforce the as-of data-access layer hiding the diagnosis code and post-cutoff events | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-006 | EPIC-002 | Demo login separating patient and clinician views | — | — | — | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-007 | EPIC-002 | Clinician sends an expiring, logged invite | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-008 | EPIC-002 | Patient opens the invite and picks a synthetic persona | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-009 | EPIC-002 | Synthetic-data banner on every screen | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-010 | EPIC-003 | Unified patient timeline with source tags and one-click drill | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-011 | EPIC-003 | Patient symptom intake saved as a FHIR QuestionnaireResponse | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-012 | EPIC-003 | Patient visit-prep sheet with suggested questions and no diagnosis or risk score | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-013 | EPIC-004 | ASAS referral and SPARTAN points rules as a unit-tested condition pack | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-014 | EPIC-004 | Calibrated gradient-boosted ML risk model with SHAP evidence items | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-015 | EPIC-004 | Risk tiers with safety wording | — | — | — | — | — | not started | not run | 0 | No tests | 0/4 tested · 0/4 passing | — |
| US-016 | EPIC-004 | Insufficient-history state with missing-evidence prompts and suggested workup | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-017 | EPIC-004 | Background job queue for extraction and scoring | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-018 | EPIC-005 | LLM extraction of cited findings from notes and imaging reports | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-019 | EPIC-005 | Local embeddings with pgvector for evidence retrieval | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
| US-020 | EPIC-005 | Cited clinician summary with a verifier that rejects uncited sentences | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-021 | EPIC-005 | Evidence-for, evidence-against and leading alternative on every flag | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-022 | EPIC-006 | Clinician worklist sorted by risk tier | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-023 | EPIC-006 | One-page clinician case summary with drill-through | — | — | — | — | — | not started | not run | 0 | No tests | 0/3 tested · 0/3 passing | — |
| US-024 | EPIC-006 | Clinician decision capture (agree / disagree / reason) | — | — | — | — | — | not started | not run | 0 | No tests | 0/2 tested · 0/2 passing | — |
<!-- sdlc:auto:end matrix -->
