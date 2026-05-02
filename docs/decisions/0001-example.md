# 0001 — Use Supabase for auth and Postgres

- **Status:** Accepted
- **Date:** 2026-04-15
- **Deciders:** Mira, Client
- **Related:** tasks/AUTH-01/, docs/architecture/README.md

## Context

We need authentication, user management, and a relational database. The project is a small
internal dashboard (< 100 users) with a fixed budget and a 3-week delivery window.
Client already has a Google Workspace, so SSO via Google is desirable.

## Decision

We will use Supabase for both auth (with Google OAuth provider) and Postgres database.

## Alternatives considered

### Custom FastAPI + Postgres + python-jose
- Full control, no vendor lock-in.
- Rejected: auth alone would eat 3-4 days of the timeline. Not worth it at this scale.

### Firebase
- Similar managed offering, mature Google SSO.
- Rejected: Firestore (NoSQL) doesn't fit our relational data model. Moving to Postgres later would be painful.

### Clerk + separate Postgres (Neon)
- Best-in-class auth UX.
- Rejected: two vendors instead of one, 2x the cost, no material gain for internal app.

## Consequences

### Positive
- Auth, DB, and row-level security in one dashboard.
- Free tier covers expected usage; paid tier is predictable.
- Client already familiar with Google login.

### Negative
- Vendor lock-in for both auth and DB.
- RLS policies require discipline — test them or they silently leak.

### Neutral
- Must maintain Supabase CLI migrations in repo (`supabase/migrations/`).

## Follow-ups

- [ ] Document auth flow in `docs/reference/integrations.md`
- [ ] Add RLS policy tests in `tests/rls/`
- [ ] Add Supabase connection env vars to `.env.example`
