# Modules

> Module-level documentation for larger projects. Empty by default.
>
> Use this when `docs/architecture/` and `docs/reference/` at the root become too large
> to navigate (typically past ~10 major components).

## Structure

Each module folder mirrors the root `docs/` structure:

```
docs/modules/<module-name>/
├── README.md           # Conceptual overview of this module
├── architecture/       # How this module is built (sub-architecture)
├── reference/          # APIs exposed by this module
└── modules/            # Sub-modules (rare — only for very large projects)
```

## When to create a module

- The project has grown past ~3000 lines of code or ~15 source folders.
- You find yourself writing "see the X part of the system" repeatedly.
- One AI session worth of context can no longer hold the whole architecture.

## When NOT to create a module

- Small automation (a single scheduled job, a single form handler).
- Under ~1000 lines of code.
- When `docs/architecture/README.md` still fits on one screen.

**For small projects: leave this folder empty or delete it.**
