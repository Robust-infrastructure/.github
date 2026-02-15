# Skill: Using Superpowers

## When to Use

Use this skill as a meta-guide for leveraging all available tools and capabilities effectively during development.

## Terminal Mastery

### Run Tests Efficiently

```bash
# Run all tests
npx vitest run

# Run specific test file
npx vitest run src/hash-chain.test.ts

# Run tests matching a pattern
npx vitest run -t "writeEvent"

# Run with coverage
npx vitest run --coverage

# Run in watch mode (background)
npx vitest --watch
```

### Type Checking

```bash
# Full type check
npx tsc --noEmit

# Watch mode
npx tsc --noEmit --watch
```

### Build

```bash
# Build with tsup
npx tsup

# Check build output
ls -la dist/
```

### Git Operations

```bash
# Always cd into the repo first
cd <RI_WORKSPACE>/ri-event-log

# Check status
git status

# Stage and commit
git add -A && git commit -m "feat(scope): description"

# Tag milestone
git tag -a v0.1.0 -m "M1: description"

# Push (after remote is set up)
git push origin main --tags
```

## Search Strategies

### Finding Code Patterns

- Use `grep_search` to find specific strings across the repo
- Use `semantic_search` for conceptual searches ("hash chain verification")
- Use `file_search` to find files by glob pattern (`**/*.test.ts`)

### Understanding Code Flow

- Use `list_code_usages` to trace how a function is called
- Read test files to understand expected behavior
- Read type definitions to understand contracts

## Multi-File Editing

When making changes that span multiple files:

1. Plan all changes first — list every file that needs modification
2. Make type changes first (they'll surface compile errors that guide the rest)
3. Use `multi_replace_string_in_file` for independent edits across files
4. Run `npx tsc --noEmit` after type changes to find remaining updates
5. Run tests after all changes to verify correctness

## Debugging Workflow

1. Read the error message completely — don't skim
2. Find the source location from the stack trace
3. Read the surrounding code (at least 20 lines of context)
4. Form a hypothesis and verify with a test
5. Fix and add regression test

## Documentation Workflow

- Update JSDoc when changing function signatures
- Update README.md when changing public API
- Update ROADMAP.md when completing tasks
- Commit docs updates with the code change, not separately

## Rules

- Always verify after changes — run tests, check types, review output
- Use parallel tool calls when operations are independent
- Read large enough context — don't make assumptions about code you haven't read
- When uncertain, read the spec (ROADMAP.md or README.md) before guessing
