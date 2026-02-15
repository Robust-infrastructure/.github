# Robust-infrastructure — Copilot Instructions

## Project Overview

This workspace contains three independent TypeScript libraries under the `Robust-infrastructure` GitHub organization. Each library is a standalone, open-source package with zero knowledge of the others.

## Repositories

| Folder | GitHub Repo | Purpose |
|--------|-------------|---------|
| `ri-event-log/` | `ri-event-log` | Append-only immutable event log with hash chain integrity |
| `ri-sandbox/` | `ri-sandbox` | Deterministic WASM execution with resource limits and isolation |
| `ri-guardrails/` | `ri-guardrails` | User profile synthesis, preference/rejection learning, three-check blocking |

## Core Principles

### 1. Independence

Each repo is **fully independent**. No repo imports from, references, or assumes the existence of any sibling repo. If a library needs external data, the caller provides it — the library never reaches out.

### 2. Determinism

All three libraries produce deterministic outputs given identical inputs. No ambient state, no hidden randomness, no timing dependencies. Tests verify determinism explicitly.

### 3. Public Open Source

All repos are public. Code, docs, and comments must be written for a public audience. No internal project references, no proprietary context assumptions.

### 4. Zero Runtime Coupling

Libraries define clear TypeScript interfaces. Callers provide implementations for storage, rendering, and external I/O. The libraries are pure logic — portable across any platform.

## Technology Stack

| Tool | Choice |
|------|--------|
| Language | TypeScript (strict mode, ESM) |
| Test framework | Vitest |
| Package manager | npm |
| Build tool | tsup (ESM + CJS dual output) |
| Linting | ESLint + @typescript-eslint |
| Formatting | Prettier |
| CI | GitHub Actions |
| Node.js | LTS (≥ 20) |

## SSH Remote Configuration

All repos use the `github-assetexpand2` SSH alias:

```bash
# ri-event-log
git remote add origin git@github-assetexpand2:Robust-infrastructure/ri-event-log.git

# ri-sandbox
git remote add origin git@github-assetexpand2:Robust-infrastructure/ri-sandbox.git

# ri-guardrails (note: repo name differs from folder)
git remote add origin git@github-assetexpand2:Robust-infrastructure/ri-guardrails.git
```

## Working Directory Rule

Always `cd` into the specific repo folder before running any commands:

```bash
cd <RI_WORKSPACE>/ri-event-log
cd <RI_WORKSPACE>/ri-sandbox
cd <RI_WORKSPACE>/ri-guardrails
```

The workspace root `RI/` is NOT a git repository. Each subfolder is its own git repo.

## Development Workflow

1. **One repo at a time** — Focus on a single repo per task. Don't interleave changes across repos.
2. **Tests first** — Write or update tests before implementing. Every function has test coverage.
3. **ROADMAP-driven** — Each repo has a `ROADMAP.md` with phased milestones. Follow the phases in order.
4. **Small commits** — Each commit represents one logical change. Commit message format in `.github/instructions/git-workflow.instructions.md`.
5. **CI green** — All tests pass, all lint checks pass, all type checks pass before committing.
