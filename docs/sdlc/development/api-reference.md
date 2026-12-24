# API Reference

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start endpoints -->
| Method | Path | Handler | Source | Summary |
|---|---|---|---|---|
| POST | /auth/login | login | `backend/app/auth.py:130` | — |
| GET | /auth/me | me | `backend/app/auth.py:138` | — |
| GET | /health | health | `backend/app/main.py:88` | Liveness probe, and the only route here that is not a stub. |
<!-- sdlc:auto:end endpoints -->

<!-- sdlc:auto:start drift -->
**Designed but missing:**

- GET /cases/{id}/events/{eventId}
- GET /cases/{id}/score
- GET /cases/{id}/summary
- GET /cases/{id}/timeline
- GET /cases/{id}/visit-prep
- GET /invites/{token}
- GET /worklist
- POST /admin/ingest
- POST /auth/logout
- POST /cases
- POST /cases/{id}/decision
- POST /cases/{id}/intake
- POST /invites

**Code only:**

- GET /auth/me
<!-- sdlc:auto:end drift -->

<!-- sdlc:auto:start source -->
Generated from commit `b944e99`
<!-- sdlc:auto:end source -->
