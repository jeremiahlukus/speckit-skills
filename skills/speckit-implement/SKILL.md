---
name: speckit-implement
description: Execute the implementation plan by working through tasks.md, keeping the spec's Verification table true, and running the project's gates. Use after /speckit-tasks, or when the user asks to implement a spec'd feature.
argument-hint: "Optional implementation guidance or task filter"
user-invocable: true
disable-model-invocation: false
---

# Speckit Implement

## User Input

```text
$ARGUMENTS
```

## Outline

1. Read `.specify/feature.json` for the feature directory.

2. **Load context**: `.specify/memory/constitution.md`, plus `spec.md`, `plan.md`
   and `tasks.md`. Read any "traps that have already bitten" section in
   `CLAUDE.md` / `AGENTS.md` — those are real bugs from this codebase, and
   reintroducing one is the likeliest way this goes wrong.

3. **Execute tasks in order.**
   - Finish each before starting the next.
   - Mark completion by changing `- [ ]` to `- [x]`.
   - Halt on failure and report it. **Do not tick a task that did not pass.**

4. **Keep the spec true as you go.** When you write a test that proves a
   requirement, fill it into that requirement's Verification row immediately — not
   at the end, when it becomes a batch of guesses. Name the test by its **exact**
   name; the checker resolves rows against the filesystem, so an approximation
   fails, and that is intended rather than an inconvenience to route around.

   If implementing revealed the requirement was wrong, change the requirement and
   say so. A spec that no longer matches the code is worse than no spec.

5. **Run the gates for real and paste the actual output.** The Verification checker
   first, then each gate from Principle III:

   ```sh
   python3 .specify/scripts/check_verification.py
   ```

   A gate is never weakened to make the change pass. If a coverage floor is short,
   write the missing test — do not raise an exclusion without justifying it in
   place. If a checker budget is legitimately higher, read the rows before pinning
   it, and say which you accepted.

6. **Report honestly.** Which tasks are done, which are not, and why. If anything
   was left incomplete, record it where this project tracks that (`task.md`, an
   issue, the spec's Open questions) — an omission is worse than an admission.

7. **Do not commit or push.** Auto-commit is off by design; commits and pushes need
   explicit approval every time.
