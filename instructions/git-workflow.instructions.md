---
applyTo: "**"
---

# Git Workflow — Robust-infrastructure

## Directory Rule

**ALWAYS `cd` into the specific repo directory before any git command:**

```bash
cd <RI_WORKSPACE>/ri-event-log
cd <RI_WORKSPACE>/ri-sandbox
cd <RI_WORKSPACE>/ri-guardrails
cd <RI_WORKSPACE>/rb-app
cd <RI_WORKSPACE>/.github
```

The workspace root `RI/` is NOT a git repo. Each subfolder is its own git repo.

## Commit Message Format

```
type(scope): Brief description

- What changed
- Why it changed
```

**Types**: `feat`, `fix`, `refactor`, `chore`, `docs`, `test`

**Scopes**: Module or area within the repo (e.g., `hash-chain`, `queries`, `profile`, `decay`, `sandbox`, `gas`, `config`)

## Examples

```
feat(hash-chain): Implement SHA-256 event linking

- Added hash chain computation on writeEvent
- Each event stores previousHash from predecessor
- Integrity verification walks chain and validates

fix(queries): Handle empty result set in temporal queries

- queryByTime returned undefined for empty ranges
- Now returns empty PaginatedResult with total: 0

test(profile): Add decay computation edge cases

- Zero-day decay returns full strength
- Negative days throws RangeError
- Half-life of 0 throws ConfigError

refactor(sandbox): Extract resource limit checking

- Moved memory/gas/timeout checks to ResourceLimiter class
- Reduced duplication across execute and restore paths

docs(readme): Add API usage examples

- Added quick-start code snippets
- Documented all public types

chore(ci): Add GitHub Actions test workflow

- Runs tests on push to main and PRs
- Node.js 20 LTS
```

## Rules

1. Commit after completing a logical unit of work — not after every line change
2. Never force-push to main
3. All tests must pass before committing
4. Type checking (`tsc --noEmit`) must pass before committing
5. One commit per logical change — don't bundle unrelated changes
6. Write commit messages for someone reading `git log` six months from now
7. **Always push after committing** — `git push origin main` (or `git push origin main --tags` when tagging). Never leave commits local-only.

## Branch Strategy

- `main` is the default branch — always working, always passing tests
- Feature branches: `feat/description`, `fix/description`
- Merge via squash-and-merge for clean history
- Delete feature branches after merge

## Tagging & Releases

- Tags follow SemVer: `v0.1.0`, `v0.2.0`, `v1.0.0`
- Tag after milestone completion (per ROADMAP.md)
- Annotated tags with milestone summary:
  ```bash
  git tag -a v0.1.0 -m "M1: Project scaffolding complete"
  ```
