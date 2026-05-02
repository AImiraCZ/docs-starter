# Constitution

> Non-negotiable rules for this project. AI agents must respect these.
> Keep this file short. If a rule needs explanation, link to an ADR.

## Code & architecture

<!-- Tech-stack-specific rules that prevent bad decisions. Examples: -->
- Python: use `pydantic` models for all external inputs. Never trust raw dicts from APIs.
- TypeScript: `strict: true` is mandatory. No `any` without a comment explaining why.
- All money values: integer minor units (cents, haléře). Never float.
- All timestamps: UTC, ISO 8601. Convert at presentation layer only.

## Security

- Never commit credentials. Use `.env` (gitignored) and `.env.example` for documentation.
- Never log request/response bodies that may contain PII or credentials.
- Never write API keys into code or tests. Use env vars or mocked values.

## Dependencies

- Add a dependency only when its value clearly exceeds the maintenance cost.
- Prefer small, well-maintained libraries. When in doubt, write it yourself.
- Document every external service dependency in `docs/reference/integrations.md`.

## Testing

<!-- Adjust to project — these are examples. -->
- Every business rule has a unit test.
- Every external integration has a contract test (with recorded response or mock).
- Tests live next to code: `src/foo/bar.py` → `src/foo/bar_test.py` (or project's equivalent convention).

## Documentation

- Every change to architecture updates `docs/architecture/`.
- Every non-trivial decision gets an ADR in `docs/decisions/`.
- Every new folder in `src/` has a `DESCRIPTION.md`.
- Commit messages reference the task (e.g. `CF-142: add rate limiting`).

## Client & deployment

<!-- Client-specific or ops-specific rules. Examples: -->
- Production deploy requires the client's approval (documented in `docs/operations/deploy.md`).
- No schema changes on production without a migration plan.
- Breaking API changes require versioning (e.g. `/v2/...`) and a migration window.
