---
applyTo: "**"
---

# Core Rules — Robust-infrastructure

## Absolute Rules

### 1. Each Repo Is Independent

Every repository under `Robust-infrastructure` is a standalone library. No repo imports from, references, or assumes the existence of any sibling repo.

- **NEVER** import from a sibling repo (`ri-event-log` must not import from `ri-sandbox`, etc.)
- **NEVER** reference sibling repo internals in comments, docs, or code
- **NEVER** create shared utility packages across repos
- **NEVER** assume a specific caller — libraries serve any consumer
- If a library needs data from another system, the **caller provides it** through the library's public API

### 2. Public Open Source Standards

All repos are public. Every file must be written for a public audience.

- **NEVER** include proprietary project references or internal codenames
- **NEVER** hardcode assumptions about a specific consuming application
- All comments, docs, and READMEs must make sense to an external contributor
- Use clear, generic terminology (e.g., "the caller" or "the consuming application")

### 3. Determinism First

All three libraries must produce deterministic outputs given identical inputs.

- No `Date.now()`, `Math.random()`, or `crypto.getRandomValues()` inside library code
- Time, randomness, and other non-deterministic inputs are **injected by the caller**
- Tests must verify determinism: same inputs → same outputs, always
- Side effects are the caller's responsibility — libraries are pure computation

### 4. Type Safety — No Shortcuts

TypeScript strict mode is mandatory. Types are documentation.

- `strict: true` in all tsconfig.json files
- No `any` types — use `unknown` and narrow
- No `@ts-ignore` or `@ts-expect-error` without a linked issue
- All public APIs must have explicit return types
- Prefer discriminated unions over boolean flags

### 5. Test Everything

Vitest is the test framework. Every public function has test coverage.

- Unit tests live in `src/__tests__/` or colocated as `*.test.ts`
- Integration tests live in `tests/`
- Coverage target: 90%+ line coverage
- Tests must be deterministic — no flaky tests, no timing dependencies
- Test names describe behavior: `"returns empty profile when no events provided"`

### 6. ROADMAP-Driven Development

Each repo has a `ROADMAP.md` with ordered milestones. Development follows the ROADMAP.

- Complete milestones in order — don't skip ahead
- Each milestone has a concrete "done" checklist
- Update ROADMAP status as milestones are completed
- Don't start a new milestone until the current one passes all checks

## File Conventions

- Source code in `src/`
- Tests colocated in `src/__tests__/` or as `*.test.ts`
- Integration tests in `tests/`
- Build output in `dist/` (gitignored)
- Configuration at repo root (`tsconfig.json`, `vitest.config.ts`, `package.json`)

## Code Style

- ESM modules (`"type": "module"` in package.json)
- Named exports (no default exports)
- Functions over classes (unless state encapsulation is genuinely needed)
- Immutable by default — use `readonly` and `Readonly<T>`
- Error handling: return `Result` types or throw typed errors — never swallow errors silently
