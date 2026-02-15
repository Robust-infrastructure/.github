# Skill: Code Review

## When to Use

Use when reviewing code changes, PRs, or newly written code for quality, correctness, and adherence to standards.

## Review Checklist

### 1. Correctness

- [ ] Does the code do what it claims?
- [ ] Are edge cases handled? (empty inputs, max values, null/undefined)
- [ ] Are error paths tested?
- [ ] Is the logic deterministic? (no hidden state, no timing dependencies)

### 2. Type Safety

- [ ] No `any` types
- [ ] All public functions have explicit return types
- [ ] Discriminated unions used where appropriate
- [ ] `readonly` used for data that shouldn't mutate
- [ ] No `@ts-ignore` or `@ts-expect-error` without justification

### 3. Testing

- [ ] Every public function has tests
- [ ] Tests cover happy path AND error cases
- [ ] Tests are deterministic (no flaky tests)
- [ ] Test names describe behavior, not implementation
- [ ] Coverage meets 90% threshold

### 4. API Design

- [ ] Public API is minimal — only expose what consumers need
- [ ] Named exports (no default exports)
- [ ] `Result` types for fallible operations (not exceptions for expected failures)
- [ ] Interface segregation — consumers don't depend on methods they don't use

### 5. Code Quality

- [ ] Functions are small and focused (< 50 lines preferred)
- [ ] No dead code or commented-out code
- [ ] Variable names describe what they hold
- [ ] No magic numbers — use named constants
- [ ] Side effects are explicit and contained

### 6. Documentation

- [ ] Public types and functions have JSDoc comments
- [ ] Complex logic has inline comments explaining "why"
- [ ] README updated if public API changed

## Feedback Format

```
**File**: `src/hash-chain.ts`
**Line**: 42
**Severity**: Error | Warning | Suggestion
**Issue**: Description of the problem
**Fix**: Suggested resolution
```

## Rules

- Review one file at a time — don't try to review everything at once
- Focus on correctness first, style second
- Don't suggest changes that are purely preference-based unless they improve clarity
- Every suggestion must have a reason — no "I'd do it differently"
