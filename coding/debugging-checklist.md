# Debugging Checklist

## 1. Define the bug
- Write expected behavior and actual behavior in one sentence each.
- Copy the exact error, stack trace and timestamp.
- Note who is affected: everyone, one user, one machine or one input.

## 2. Reproduce
- Find the shortest reliable steps.
- Record versions, config and environment variables (redact secrets).
- If it is intermittent, add logging and suspect timing, shared state or external services.

## 3. Read the evidence
- Start at the deepest frame in your own code.
- Check the first error, not only the last; later ones are often side effects.
- Ask what changed: code, dependencies, data or infrastructure.

## 4. Isolate
- Halve the search space: disable code, shrink input or use `git bisect`.
- Replace external calls with fixed responses.
- Verify assumptions by printing or inspecting real values and types.

## 5. Hypothesize and test
- State one cause and what result would disprove it.
- Change one thing at a time.
- Keep notes on what you ruled out.

## 6. Fix
- Fix the cause, not the symptom.
- Add a test that fails before the fix and passes after.
- Search for the same mistake elsewhere.

## 7. Verify
- Rerun the original reproduction steps.
- Run the full test suite.
- Remove temporary logging and debug code.
- Watch logs after deploying, and know how to roll back.

## When stuck
- Explain the problem out loud, line by line.
- Confirm you are running the code you think you are.
- Take a break, then ask for help with your notes and a minimal example.
