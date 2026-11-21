# Frontend implementation guide

## Observed state
`webapp` is a React 19, TypeScript and Vite 8 workspace with `dev`, `build`, `lint`, and `preview` scripts. Its inspected `src/App.tsx` remains the starter counter/page; the product UI is **not** implemented at this snapshot.

## Proposed delivery slices (roadmap Phases 13–14)
1. App shell: routing, design tokens, reusable accessible controls, navigation, errors/empty/loading states.
2. Typed API client from `gateway-service/api/generated.ts`; request cancellation and auth/session handling.
3. Registration, login, session expiry, verification and password reset; test cross-tab and refresh behavior.
4. Workspace selection, membership and project navigation.
5. Task list, task details and create/update operations.
6. Board view, drag/drop plus keyboard alternative, optimistic updates with safe rollback.
7. Filters, search, deep links, preserved navigation context, mobile and accessibility verification.

## UX/data consistency rules
- Read from one public gateway origin; do not call internal services from browser code.
- Server response after mutation is authoritative; recover from stale `version` conflicts.
- Preserve task query/filter context in URL where appropriate.
- Never store privileged authorization decisions in the UI; backend rechecks permissions.
- Do not permanently store access tokens in browser storage where safer session design is supported.

## Exit criteria for frontend MVP
Registration/login through task completion works end-to-end; no broken keyboard path; error states verified; E2E coverage for key workflows; bundle/performance checked; frontend CI quality checks added.
