# Skill: Brainstorming

## When to Use

Use when exploring design decisions, API shapes, trade-offs, or alternative approaches within a single repo.

## Process

### 1. Frame the Question

State the decision clearly:
- What are we deciding?
- What constraints exist?
- What are the success criteria?

### 2. Enumerate Options

List at least 2 concrete options. For each:
- **How it works** (concrete, not hand-wavy)
- **Pros** (specific advantages)
- **Cons** (specific disadvantages)
- **Risk** (what could go wrong)

### 3. Compare Systematically

Use a comparison table:

| Criteria | Option A | Option B |
|----------|----------|----------|
| Simplicity | ... | ... |
| Performance | ... | ... |
| Testability | ... | ... |
| Extensibility | ... | ... |

### 4. Decide or Defer

- If one option is clearly better: decide and document why
- If more information is needed: list what's needed and move on
- If it doesn't matter much: pick the simpler option

### 5. Record the Decision

Add a brief note in the relevant file (ROADMAP.md, README.md, or a comment in code) explaining:
- What was decided
- Why
- What alternatives were rejected

## Rules

- Stay within the repo boundary — don't design cross-repo interactions
- Concrete over abstract — use code snippets, not prose descriptions
- Time-box: brainstorming sessions should conclude within the conversation, not spiral
- Test the decision: ask "can I write a test for this?" — if not, rethink
