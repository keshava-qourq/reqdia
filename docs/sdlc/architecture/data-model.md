# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| role | text | False | — | False |
| email | text | False | — | False |
| password_hash | text | False | — | False |
| display_name | text | False | — | True |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token | text | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |
| created_at | timestamptz | False | — | False |

### invites

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| clinician_id | uuid | False | users.id | False |
| token | text | False | — | False |
| expires_at | timestamptz | False | — | False |
| created_at | timestamptz | False | — | False |

### invite_accesses

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| invite_id | uuid | False | invites.id | False |
| opened_at | timestamptz | False | — | False |

### personas

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| name | text | False | — | False |
| synthetic_patient_id | text | False | — | False |

### cases

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| invite_id | uuid | False | invites.id | True |
| persona_id | uuid | False | personas.id | False |
| clinician_id | uuid | False | users.id | False |
| patient_id | text | False | — | False |
| as_of_date | date | False | — | False |
| status | text | False | — | False |
| created_at | timestamptz | False | — | False |

### events

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| patient_id | text | False | — | False |
| event_time | timestamptz | False | — | False |
| event_type | text | False | — | False |
| code_system | text | False | — | True |
| code | text | False | — | True |
| normalized_concept | text | False | — | True |
| unmapped | boolean | False | — | False |
| value | text | False | — | True |
| unit | text | False | — | True |
| source_type | text | False | — | False |
| source_ref | text | False | — | True |
| is_axspa_dx | boolean | False | — | False |
| confidence | numeric | False | — | True |
| text | text | False | — | True |

### event_sources

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| event_id | uuid | False | events.id | False |
| source_type | text | False | — | False |
| source_ref | text | False | — | True |

### event_embeddings

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| event_id | uuid | False | events.id | False |
| patient_id | text | False | — | False |
| sentence_text | text | False | — | False |
| embedding | vector | False | — | False |

### questionnaire_responses

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| case_id | uuid | False | cases.id | False |
| patient_id | text | False | — | False |
| fhir_json | jsonb | False | — | False |
| submitted_at | timestamptz | False | — | False |

### scores

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| case_id | uuid | False | cases.id | False |
| probability | numeric | False | — | True |
| tier | text | False | — | False |
| model_version | text | False | — | False |
| data_version | text | False | — | False |
| reachable_history_months | numeric | False | — | True |
| insufficient_reason | text | False | — | True |
| created_at | timestamptz | False | — | False |

### rule_results

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| score_id | uuid | False | scores.id | False |
| criterion | text | False | — | False |
| status | text | False | — | False |
| detail | text | False | — | True |

### evidence_items

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| score_id | uuid | False | scores.id | False |
| kind | text | False | — | False |
| direction | text | False | — | False |
| text | text | False | — | False |
| event_id | uuid | False | events.id | True |
| weight | numeric | False | — | True |

### summaries

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| case_id | uuid | False | cases.id | False |
| audience | text | False | — | False |
| model_version | text | False | — | False |
| created_at | timestamptz | False | — | False |

### summary_sentences

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| summary_id | uuid | False | summaries.id | False |
| position | integer | False | — | False |
| text | text | False | — | False |
| verified | boolean | False | — | False |

### summary_citations

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| summary_sentence_id | uuid | False | summary_sentences.id | False |
| event_id | uuid | False | events.id | False |

### flags

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| case_id | uuid | False | cases.id | False |
| evidence_for | jsonb | False | — | True |
| evidence_against | jsonb | False | — | True |
| leading_alternative | text | False | — | True |
| missing_evidence | jsonb | False | — | True |
| model_version | text | False | — | False |
| data_version | text | False | — | False |
| complete | boolean | False | — | False |

### decisions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| case_id | uuid | False | cases.id | False |
| clinician_id | uuid | False | users.id | False |
| decision | text | False | — | False |
| reason | text | False | — | True |
| model_version | text | False | — | False |
| created_at | timestamptz | False | — | False |

### jobs

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| job_type | text | False | — | False |
| case_id | uuid | False | cases.id | True |
| status | text | False | — | False |
| retries | integer | False | — | False |
| error | text | False | — | True |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### load_reports

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| run_id | text | False | — | False |
| skipped_resource_type | text | False | — | True |
| record_count | integer | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | invites | one-to-many |
| invites | invite_accesses | one-to-many |
| invites | cases | one-to-many |
| personas | cases | one-to-many |
| cases | questionnaire_responses | one-to-many |
| cases | scores | one-to-many |
| scores | rule_results | one-to-many |
| scores | evidence_items | one-to-many |
| cases | summaries | one-to-many |
| summaries | summary_sentences | one-to-many |
| summary_sentences | summary_citations | one-to-many |
| cases | flags | one-to-many |
| cases | decisions | one-to-many |
| cases | jobs | one-to-many |
| events | event_sources | one-to-many |
| events | event_embeddings | one-to-many |
| events | evidence_items | one-to-many |
| events | summary_citations | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    text role
    text email
    text password_hash
    text display_name
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    text token
    timestamptz expires_at
    timestamptz revoked_at
    timestamptz created_at
  }
  invites {
    uuid id PK
    uuid clinician_id FK
    text token
    timestamptz expires_at
    timestamptz created_at
  }
  invite_accesses {
    uuid id PK
    uuid invite_id FK
    timestamptz opened_at
  }
  personas {
    uuid id PK
    text name
    text synthetic_patient_id
  }
  cases {
    uuid id PK
    uuid invite_id FK
    uuid persona_id FK
    uuid clinician_id FK
    text patient_id
    date as_of_date
    text status
    timestamptz created_at
  }
  events {
    uuid id PK
    text patient_id
    timestamptz event_time
    text event_type
    text code_system
    text code
    text normalized_concept
    boolean unmapped
    text value
    text unit
    text source_type
    text source_ref
    boolean is_axspa_dx
    numeric confidence
    text text
  }
  event_sources {
    uuid id PK
    uuid event_id FK
    text source_type
    text source_ref
  }
  event_embeddings {
    uuid id PK
    uuid event_id FK
    text patient_id
    text sentence_text
    vector embedding
  }
  questionnaire_responses {
    uuid id PK
    uuid case_id FK
    text patient_id
    jsonb fhir_json
    timestamptz submitted_at
  }
  scores {
    uuid id PK
    uuid case_id FK
    numeric probability
    text tier
    text model_version
    text data_version
    numeric reachable_history_months
    text insufficient_reason
    timestamptz created_at
  }
  rule_results {
    uuid id PK
    uuid score_id FK
    text criterion
    text status
    text detail
  }
  evidence_items {
    uuid id PK
    uuid score_id FK
    text kind
    text direction
    text text
    uuid event_id FK
    numeric weight
  }
  summaries {
    uuid id PK
    uuid case_id FK
    text audience
    text model_version
    timestamptz created_at
  }
  summary_sentences {
    uuid id PK
    uuid summary_id FK
    integer position
    text text
    boolean verified
  }
  summary_citations {
    uuid id PK
    uuid summary_sentence_id FK
    uuid event_id FK
  }
  flags {
    uuid id PK
    uuid case_id FK
    jsonb evidence_for
    jsonb evidence_against
    text leading_alternative
    jsonb missing_evidence
    text model_version
    text data_version
    boolean complete
  }
  decisions {
    uuid id PK
    uuid case_id FK
    uuid clinician_id FK
    text decision
    text reason
    text model_version
    timestamptz created_at
  }
  jobs {
    uuid id PK
    text job_type
    uuid case_id FK
    text status
    integer retries
    text error
    timestamptz created_at
    timestamptz updated_at
  }
  load_reports {
    uuid id PK
    text run_id
    text skipped_resource_type
    integer record_count
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ invites : "one-to-many"
  invites ||--o{ invite_accesses : "one-to-many"
  invites ||--o{ cases : "one-to-many"
  personas ||--o{ cases : "one-to-many"
  cases ||--o{ questionnaire_responses : "one-to-many"
  cases ||--o{ scores : "one-to-many"
  scores ||--o{ rule_results : "one-to-many"
  scores ||--o{ evidence_items : "one-to-many"
  cases ||--o{ summaries : "one-to-many"
  summaries ||--o{ summary_sentences : "one-to-many"
  summary_sentences ||--o{ summary_citations : "one-to-many"
  cases ||--o{ flags : "one-to-many"
  cases ||--o{ decisions : "one-to-many"
  cases ||--o{ jobs : "one-to-many"
  events ||--o{ event_sources : "one-to-many"
  events ||--o{ event_embeddings : "one-to-many"
  events ||--o{ evidence_items : "one-to-many"
  events ||--o{ summary_citations : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
