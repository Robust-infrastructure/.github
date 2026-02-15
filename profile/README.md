# Robust Infrastructure

**Deterministic, portable TypeScript libraries for event sourcing, sandboxed execution, and adaptive safeguards.**

Each library is independent, zero-coupling, and platform-agnostic — designed to be consumed by any application.

## Libraries

| Package | Description | npm |
|---------|-------------|-----|
| [ri-event-log](https://github.com/Robust-infrastructure/ri-event-log) | Append-only immutable event log with hash chain integrity | [![npm](https://img.shields.io/npm/v/ri-event-log)](https://www.npmjs.com/package/ri-event-log) |
| [ri-sandbox](https://github.com/Robust-infrastructure/ri-sandbox) | Deterministic WASM execution with resource limits and isolation | [![npm](https://img.shields.io/npm/v/ri-sandbox)](https://www.npmjs.com/package/ri-sandbox) |
| [ri-guardrails](https://github.com/Robust-infrastructure/ri-guardrails) | User profile synthesis, preference/rejection learning, three-check blocking | [![npm](https://img.shields.io/npm/v/ri-guardrails)](https://www.npmjs.com/package/ri-guardrails) |

## Principles

- **Independence** — Each library is fully standalone. No cross-repo imports.
- **Determinism** — Same inputs always produce same outputs. No ambient state.
- **Pure logic** — Libraries define interfaces; callers provide storage and I/O.
- **TypeScript strict mode** — No `any`, no `@ts-ignore`, explicit return types.

## License

MIT
