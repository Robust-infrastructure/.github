---
applyTo: "**/*.md"
---

# Documentation Standards — Robust-infrastructure

## Markdown Style

- Headings: `#` for title, `##` for major sections, `###` for subsections (max 4 levels)
- Lists: `-` for unordered, `1.` for ordered sequences that matter
- Code blocks: Use language hints (`typescript`, `json`, `bash`)
- Tables: Use for structured comparisons, API surfaces, configuration
- Blockquotes: Use `>` for callouts, warnings, important notes

## Terminology

Each repo uses its own domain terminology. Keep it consistent within each repo.

### ri-event-log Terms

| Term | Meaning |
|------|---------|
| event | An immutable record in the log |
| hash chain | SHA-256 linked list connecting events |
| snapshot | Compacted state at a point in time |
| tiered storage | Hot (IndexedDB) vs archive (export) |
| temporal query | Reconstructing state at a past timestamp |
| compaction | Creating snapshots to speed up reconstruction |

### ri-sandbox Terms

| Term | Meaning |
|------|---------|
| sandbox instance | An isolated WASM execution environment |
| gas | Computation budget — counts instructions |
| host function | A function injected from the host into WASM |
| memory pressure | System-wide memory usage level |
| deterministic seed | Caller-provided PRNG seed |
| snapshot | Serialized execution state for restore |

### ri-guardrails Terms

| Term | Meaning |
|------|---------|
| profile | Synthesized user preferences, rejections, vocabulary, patterns |
| preference | A positive signal with decay |
| rejection | A negative signal — soft (decays) or hard (permanent) |
| three-check blocking | Clarity + profile conflict + feasibility gates |
| half-life decay | Time-based signal strength reduction |
| calibration | Recording decision outcomes for profile optimization |

## Writing Rules

- Present tense, declarative voice ("The function returns..." not "The function will return...")
- Concrete numbers over vague qualifiers ("< 5ms" not "fast")
- Mark unknowns: `TBD:` prefix for undecided items
- Code examples are working TypeScript — not pseudocode
- API docs use JSDoc/TSDoc format in source, markdown in READMEs
