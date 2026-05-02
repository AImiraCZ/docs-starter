# Gotchas

> Short log of non-obvious issues and their fixes. Append-only.
> When you hit something that cost you > 20 minutes to figure out, write it down.
> When this file grows past ~40 entries, split by topic (gotchas-auth.md, gotchas-deploy.md, etc.).

## Format

```
### YYYY-MM-DD — Short symptom

**Symptom:** What you saw.
**Cause:** What was actually wrong.
**Fix:** What resolved it.
**Related:** Link to ADR, task, or external issue if applicable.
```

## Log

### 2026-04-10 — Supabase auth returns 401 on valid token

**Symptom:** Requests with valid JWT got 401 from `/api/me` endpoint.
**Cause:** Supabase project URL in `.env.production` pointed to a different project (leftover from staging).
**Fix:** Corrected `SUPABASE_URL` and added a healthcheck that verifies project ID at boot.
**Related:** tasks/AUTH-03/
