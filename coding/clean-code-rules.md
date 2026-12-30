# Clean Code Rules

## Naming
- Name by intent: `days_until_expiry`, not `d`.
- Use verbs for functions and nouns for data and classes.
- Prefix booleans with `is`, `has` or `can`.
- Use one word per concept; do not mix `fetch`, `get` and `load` without reason.
- Include units where ambiguous: `timeout_ms`.

## Functions
- Do one job at one level of abstraction.
- Keep parameters few; group related ones into an object.
- Avoid boolean flags that switch behavior; write two functions.
- Return early to reduce nesting.
- Make side effects obvious from the name.

## Modularity
- Separate business logic from input, output and frameworks.
- Keep things that change together close together.
- Depend on small interfaces, not internal details.
- Avoid circular imports and catch-all `utils` files.

## Errors and comments
- Fail loudly on invalid state; never silently swallow exceptions.
- Comment why, not what.
- Delete commented-out code; version control remembers it.

## Refactoring
- Have tests in place first.
- Make small steps and run tests after each.
- Keep refactoring commits separate from behavior changes.
- Extract duplication once the pattern is clear, often on the third occurrence.
- Improve what you touch; avoid sweeping rewrites without a concrete goal.

## Before committing
- [ ] Would a new reader understand this without you?
- [ ] Are names accurate after the changes?
- [ ] Is dead code removed?
- [ ] Do formatter, linter and tests pass?
