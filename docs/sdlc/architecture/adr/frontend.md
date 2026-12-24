<!-- sdlc:auto:start adr -->
# ADR-0001: Use React for Frontend

Status: Accepted  
Date: 2026-12-24

## Context and Problem Statement

Which Frontend technology does the project use? Decided in architecture v1.

## Considered Options

- React
- Angular
- Vue

## Decision Outcome

Chosen option: React, because Approved stack: React 19 (built as a Next.js/TypeScript app). One responsive codebase serves both the patient (mobile timeline, intake, visit-prep) and clinician (worklist, one-page summary with drill-through) audiences, and React's component model fits the clickable timeline and drill-into-any-evidence-item interaction. Reads the API base URL from NEXT_PUBLIC_API_BASE_URL.

## Consequences

React 19 with TypeScript gives type safety across the shared UI; SSR features of Next.js are unused beyond serving the build. The SPA is on its own origin and talks to the API only over Bearer tokens.
<!-- sdlc:auto:end adr -->