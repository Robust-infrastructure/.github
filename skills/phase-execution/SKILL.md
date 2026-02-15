# Skill: Phase Execution

## When to Use

Use when implementing a milestone from the ROADMAP.md. This skill ensures systematic, high-quality milestone completion.

## Process

### 1. Read the Milestone

Before writing any code:
- Read the milestone definition in ROADMAP.md
- Read all tasks and "Done When" criteria
- Identify dependencies — ensure prerequisite milestones are complete
- Understand the scope boundary — what's IN this milestone, what's NOT

### 2. Plan the Implementation Order

Order tasks by dependency:
1. Types and interfaces first (they define the contract)
2. Core logic (the implementation)
3. Error handling (edge cases, failure modes)
4. Tests (verify everything works)
5. Integration (wire it into the public API)

### 3. Implement Incrementally

For each task:
1. Mark it `[~]` in ROADMAP.md
2. Write the types / interface changes
3. Write the tests (at least stubs)
4. Implement the logic
5. Make tests pass
6. Mark it `[x]` in ROADMAP.md
7. Commit

### 4. Verify the Milestone

Before marking the milestone complete:
- [ ] All tasks are `[x]`
- [ ] All "Done When" criteria are satisfied
- [ ] `npx tsc --noEmit` passes (zero type errors)
- [ ] `npx vitest run` passes (all tests green)
- [ ] `npx vitest run --coverage` meets thresholds (90% lines, 85% branches, 90% functions)
- [ ] No `TODO` or `FIXME` comments left in new code
- [ ] Public API is documented with JSDoc
- [ ] README.md updated if the public API changed
- [ ] README.md reflects current milestone status and any new features

### 5. Complete the Milestone

1. Update ROADMAP.md — milestone status → `COMPLETE`
2. Commit with milestone completion message:
   ```
   feat(scope): Complete M1 — Project scaffolding
   
   - All tasks done, all tests passing
   - Coverage: 95% lines, 90% branches
   ```
3. Tag the commit:
   ```bash
   git tag -a v0.1.0 -m "M1: Project scaffolding complete"
   ```
4. **Push immediately** — never leave commits or tags local-only:
   ```bash
   git push origin main --tags
   ```
5. Move to the next milestone

## Rules

- **One milestone at a time** — don't work on M3 while M2 is incomplete
- **Tests before commit** — never commit code that doesn't pass all tests
- **Types before logic** — define interfaces before implementing them
- **Small commits** — one logical change per commit, not one commit per milestone
- **Update ROADMAP as you go** — don't batch-update at the end
- **No scope creep** — if you discover something that should be in this milestone but isn't listed, add the task first, then implement it
