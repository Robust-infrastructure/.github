---
applyTo: "**/ROADMAP.md"
---

# ROADMAP Tracking — Robust-infrastructure

## ROADMAP Structure

Each repo has a `ROADMAP.md` at its root with ordered milestones.

## Status Markers

Use these exact markers in ROADMAP.md:

| Marker | Meaning |
|--------|---------|
| `[ ]` | Not started |
| `[~]` | In progress |
| `[x]` | Complete |
| `[!]` | Blocked (add reason) |

## Milestone Format

```markdown
## M1: Milestone Name (Status: NOT STARTED | IN PROGRESS | COMPLETE)

**Goal**: One-sentence summary of what this milestone achieves.

**Depends on**: M0 (or "None" for the first milestone)

### Tasks

- [ ] Task description (concrete, testable)
- [ ] Another task

### Done When

- [ ] Concrete condition that proves this milestone is complete
- [ ] Another condition
```

## Rules

1. **Sequential execution**: Complete milestones in order. Don't skip ahead.
2. **One milestone at a time**: Always execute exactly one milestone per user request. After completing a milestone (commit, tag, push), **stop and report** — do not automatically proceed to the next milestone. Wait for the user to say "proceed" or explicitly request the next milestone.
3. **Update as you go**: Mark tasks `[x]` as they're completed, `[~]` when in progress.
4. **Milestone status**: Update the status in the heading when starting/completing.
5. **Tag on completion**: Create a git tag when a milestone is complete.
6. **No phantom tasks**: Every task must be concrete enough to verify. "Improve performance" is not a task. "Reduce query time to < 50ms for 10K events" is.
7. **Dependencies are explicit**: If a milestone depends on another, state it. If it depends on nothing, state "None".
8. **Always update README.md when updating ROADMAP.md**: The README must always reflect the current project state — completed milestones, available APIs, and current status. When a milestone is completed, update the README to document any new public API, usage examples, or status changes.
