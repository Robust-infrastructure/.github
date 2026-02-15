---
applyTo: "**/*.ts"
---

# TypeScript Development — Robust-infrastructure

## Project Configuration

### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "outDir": "dist",
    "rootDir": "src",
    "isolatedModules": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

### vitest.config.ts

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node', // or 'jsdom' for browser APIs
    coverage: {
      provider: 'v8',
      reporter: ['text', 'lcov'],
      thresholds: { lines: 90, branches: 85, functions: 90 },
    },
  },
});
```

## Code Patterns

### Public API Design

```typescript
// ✅ Named exports with explicit types
export function createEventLog(config: EventLogConfig): EventLog { ... }

// ❌ Default exports
export default class EventLog { ... }

// ✅ Result types for fallible operations
export type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

// ❌ Throwing for expected failures
throw new Error("Event not found"); // Use Result instead
```

### Immutability

```typescript
// ✅ Readonly interfaces
interface Event {
  readonly id: string;
  readonly timestamp: string;
  readonly type: string;
  readonly payload: Readonly<Record<string, unknown>>;
}

// ✅ Readonly function parameters
function processEvents(events: readonly Event[]): ProcessResult { ... }
```

### Error Types

```typescript
// ✅ Discriminated union errors
type EventLogError =
  | { code: 'INTEGRITY_VIOLATION'; chain: string; position: number }
  | { code: 'STORAGE_FULL'; usedBytes: number; maxBytes: number }
  | { code: 'INVALID_QUERY'; field: string; reason: string };

// ✅ Typed Result
type WriteResult = Result<Event, EventLogError>;
```

### Testing Patterns

```typescript
import { describe, it, expect } from 'vitest';

describe('writeEvent', () => {
  it('appends event with correct hash chain link', () => {
    // Arrange
    const log = createEventLog(testConfig);

    // Act
    const result = log.writeEvent({ type: 'test', payload: {} });

    // Assert
    expect(result.ok).toBe(true);
    if (result.ok) {
      expect(result.value.previousHash).toBeDefined();
    }
  });

  it('returns error when storage is full', () => {
    // ...
  });
});
```

## File Organization

```
src/
├── index.ts              # Public API (re-exports only)
├── types.ts              # All public types
├── errors.ts             # Error types and constructors
├── [module]/
│   ├── [module].ts       # Implementation
│   └── [module].test.ts  # Unit tests (colocated)
└── __tests__/
    └── integration.test.ts
tests/
└── e2e.test.ts           # End-to-end tests
```

## Naming Conventions

| Item | Convention | Example |
|------|-----------|---------|
| Files | kebab-case | `hash-chain.ts` |
| Types/Interfaces | PascalCase | `EventLog`, `SandboxConfig` |
| Functions | camelCase | `createEventLog`, `verifyIntegrity` |
| Constants | SCREAMING_SNAKE | `MAX_EVENTS_PER_QUERY`, `DEFAULT_GAS_LIMIT` |
| Test files | `.test.ts` suffix | `hash-chain.test.ts` |
| Config files | kebab-case | `vitest.config.ts`, `tsconfig.json` |

## Build & Publish

- Build with `tsup` — produces ESM + CJS dual output
- Entry point: `src/index.ts`
- Types: `dist/index.d.ts`
- Package exports field:
  ```json
  {
    "exports": {
      ".": {
        "import": "./dist/index.js",
        "require": "./dist/index.cjs",
        "types": "./dist/index.d.ts"
      }
    }
  }
  ```
