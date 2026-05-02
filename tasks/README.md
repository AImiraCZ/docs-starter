# Tasks

> TO BE specifications and task history. Cold storage — AI agents don't read this by default.
> Only accessed when explicitly working on a task.

## Structure

```
tasks/
├── <EPIC-KEY>/                 # e.g. AUTH, INVOICING, CF-100
│   ├── README.md               # Scope of the epic — what and why
│   ├── spec/                   # TO BE spec for the whole epic (optional, for larger epics)
│   │   └── ...
│   ├── <TASK-KEY>/             # e.g. AUTH-01, CF-142
│   │   ├── assignment.md       # What to do and why
│   │   ├── plan.md             # How to do it
│   │   └── changelog.md        # What actually got done
│   └── <TASK-KEY-2>/
│       └── ...
```

## Lifecycle

1. **New task:** create `tasks/<EPIC>/<TASK>/` with `assignment.md` and `plan.md`.
   These are TO BE — they describe intent, not current state.
2. **During work:** update `plan.md` if approach shifts. Keep it reflecting current intent.
3. **On merge:** write `changelog.md` summarizing what was actually done.
4. **After merge:** update `docs/` (AS IS) to reflect new system state.
   The task folder stays as historical record — never edited again.

## Naming

- Epic key: short, CAPS, stable over time. `AUTH`, `INVOICING`, `RATE-LIMIT`.
- Task key: epic + number. `AUTH-01`, `AUTH-02`, or Jira/Linear ID if you use them.

## Rule for AI agents

**Do not auto-read task folders.** Read them only when:
- The user explicitly references a task (e.g. "continue task CF-142").
- The user asks you to create a new task.
- The user asks about the history of a specific feature.

Reading everything in `tasks/` wastes context for no gain — the current system state lives in `docs/`.
