# Decisions

> Architecture Decision Records. Append-only log of non-trivial decisions.

## Why ADRs

- Remember *why* we chose X over Y, months later.
- Onboard new devs and AI agents without repeating the same debate.
- Separate reasoning (here) from implementation (code) and execution log (tasks/).

## When to write one

Write an ADR when you:
- Pick a library, framework, or external service (and rejected alternatives exist)
- Change a pattern that affects multiple parts of the codebase
- Accept a trade-off worth remembering (security vs. UX, cost vs. speed)
- Say no to something the client or a teammate asked for, with reasoning

**Don't** write an ADR for:
- Trivial choices (variable naming, single-function refactor)
- Reversible local decisions

## Numbering

Sequential, zero-padded: `0001`, `0002`, ... Use the next free number.

## Template

Copy `_template.md` when creating a new ADR.

## Index

<!-- Keep this list sorted by number. Update when adding ADRs. -->
- [0001 — Example decision](0001-example.md)
