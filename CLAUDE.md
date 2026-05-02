# CLAUDE.md

<!--
Hlavní entry point pro AI coding agenty. Zdroj pravdy — nikdy se needituje přes AGENTS.md.
AGENTS.md v tomto repu je symlink na tento soubor (pro Codex, Cursor a další nástroje,
které čtou otevřený standard AGENTS.md).
-->

> Entry point for AI coding agents. Keep this file short (< 150 lines).
> For humans: read README.md. For full docs: see `docs/`.

## Project overview

<!-- ONE-LINER: What does this project do? Who uses it? -->
Example: "Internal invoicing automation for Client X. Pulls orders from Shopify, generates invoices in Fakturoid, emails customers. Runs as scheduled Cloud Function."

## Tech stack

<!-- List primary languages, frameworks, runtime. Be concrete. -->
- Language: [Python 3.12 / Node 20 / TypeScript / ...]
- Framework: [FastAPI / Next.js 15 / n8n / ...]
- Runtime: [Cloud Run / Vercel / self-hosted Docker / ...]
- Data: [Supabase / Postgres / none]

## Where to find what

**Read these first when starting any task:**
- `docs/constitution.md` — non-negotiable rules for this project
- `docs/architecture/` — how the system is built today (AS IS)
- `docs/operations/` — how to run, deploy, troubleshoot

**Look here when implementing:**
- `src/` — application code (each folder has `DESCRIPTION.md`)
- `docs/reference/` — API endpoints, data models, integrations
- `docs/decisions/` — why things are the way they are (ADRs)

**Look here for business context:**
- `docs/business/` — why this project exists, who's the client, SLAs
- `docs/modules/<name>/` — module-level docs if the project grew large enough to need them

**Active work (cold storage — read only when working on a task):**
- `tasks/<EPIC>/<TASK>/` — specifications, plans, changelogs

## Common commands

```bash
# Install
[e.g. uv sync / pnpm install / poetry install]

# Run locally
[e.g. uv run python -m app / pnpm dev]

# Test
[e.g. uv run pytest / pnpm test]

# Deploy
[e.g. gcloud run deploy / vercel --prod]
```

## Documentation maintenance rules

These rules keep the docs usable across sessions. Follow them automatically.

**When implementing a new feature:**
1. Before coding: create `tasks/<EPIC>/<TASK>/assignment.md` (what and why) and `plan.md` (how).
2. While coding: update `plan.md` if the approach changes — keep it reflecting current intent.
3. After merging: update `docs/architecture/` and `docs/reference/` to reflect the new AS IS state.
4. After merging: write `tasks/<EPIC>/<TASK>/changelog.md` summarizing what was actually done.

**When making an architectural decision** (choice of library, DB, pattern, etc.):
- Create `docs/decisions/NNNN-short-title.md` using the ADR template in `docs/decisions/_template.md`.
- ADRs are append-only. Never edit a merged ADR — supersede it with a new one.

**When adding a new folder in `src/`:**
- Create `src/<new-folder>/DESCRIPTION.md` describing what lives there, what it exports, what it depends on.

**When fixing a non-obvious bug or hitting an integration gotcha:**
- Add a short entry to `docs/gotchas.md` with date, symptom, cause, fix.

## Project-specific rules

<!--
Add anything an agent needs to respect that isn't obvious from code.
Examples:
- "All money values are stored as integer minor units (cents), never as float."
- "Never call the Fakturoid API directly from handlers — always through services/fakturoid.py."
- "When adding env vars: add to .env.example, document in docs/operations/env.md, never commit .env."
-->

## External docs (via Context7 MCP)

For up-to-date documentation of third-party libraries (FastAPI, Next.js, Supabase SDK, etc.),
use the Context7 MCP tool. Example prompt: "use Context7 to get current FastAPI dependency injection docs".
