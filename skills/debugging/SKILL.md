# Skill: Debugging

## When to Use

Use when diagnosing test failures, runtime errors, type errors, or unexpected behavior in any of the repos.

## Process

### 1. Reproduce

Before diagnosing, confirm the failure:
- Run the failing test in isolation: `npx vitest run path/to/test.test.ts`
- Check the exact error message and stack trace
- Note whether the failure is deterministic or intermittent

### 2. Isolate

Narrow down the failing component:
- Is it a type error? → Check `npx tsc --noEmit`
- Is it a test failure? → Read the assertion error closely
- Is it a runtime error? → Check the stack trace for the origin
- Is it a build error? → Check `npx tsup` output

### 3. Hypothesize

Form a specific hypothesis:
- "The hash chain is broken because `previousHash` is set before the event is written"
- "The decay formula returns NaN when `halfLifeDays` is 0"
- **NOT** vague hypotheses like "something is wrong with the hash"

### 4. Verify

Test the hypothesis:
- Add a targeted test case that exercises the exact failure condition
- Use `console.log` or debugger at the suspected failure point
- Check input values at each step of the computation

### 5. Fix

Apply the minimal fix:
- Fix the root cause, not the symptom
- Add a regression test that would catch this failure
- Verify the fix doesn't break other tests: `npx vitest run`

### 6. Post-Mortem (if significant)

For bugs that took > 30 minutes to diagnose:
- What was the root cause?
- Why wasn't it caught by existing tests?
- What test should be added to prevent recurrence?

## Common Patterns

### Type Errors

```bash
npx tsc --noEmit 2>&1 | head -30
```
Read the full error — TypeScript errors are precise but verbose. The last line usually has the most useful information.

### Test Failures

```bash
npx vitest run --reporter=verbose path/to/test.test.ts
```
Compare `expected` vs `received` — often reveals off-by-one, wrong property name, or missing field.

### Determinism Bugs

Run the same test 10 times:
```bash
for i in {1..10}; do npx vitest run path/to/test.test.ts; done
```
If it fails intermittently, look for: `Date.now()`, `Math.random()`, `Promise.race`, unordered `Map` iteration.

## Rules

- Don't guess — verify each hypothesis with data
- Minimal fixes — don't refactor while debugging
- Add regression tests for every significant bug
- If stuck for > 30 minutes, step back and re-read the specification
