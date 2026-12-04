---
name: speckit-implement
description: Implement a spec'd change — work through tasks.md (or, for a small amendment, the pending Verification rows), keep the spec's Verification table true, run the project's gates, and close the spec out. Use after /speckit-tasks or after a small /speckit-specify amendment, or when the user asks to implement a spec'd feature.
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

2. **Load context**: `.specify/memory/constitution.md`, plus `spec.md`, and
   `plan.md` and `tasks.md` where they exist. Read any "traps that have already
   bitten" section in `CLAUDE.md` / `AGENTS.md` — those are real bugs from this
   codebase, and reintroducing one is the likeliest way this goes wrong.

3. **Find the work.**
   - **`tasks.md` exists** — execute it in order. Finish each task before starting
     the next, and mark completion by changing `- [ ]` to `- [x]`.
   - **No `tasks.md`** — this is a small amendment. The work is every `—` row in
     the spec's Verification table: for each, write the failing test, make it
     pass, name it in the row. Nothing else needs tracking.

   Either way: halt on failure and report it. **Do not tick a task, or fill a row,
   for something that did not pass.**

4. **Keep the spec true as you go.** When you write a test that proves a
   requirement, fill it into that requirement's Verification row immediately — not
   at the end, when it becomes a batch of guesses. Name the test by its **exact**
   name; the checker resolves rows against the filesystem, so an approximation
   fails, and that is intended rather than an inconvenience to route around.

   If implementing revealed the requirement was wrong, change the requirement and
   say so. A spec that no longer matches the code is worse than no spec.

5. **Run the gates for real and paste the actual output.** Find the
   constitution's gates principle by its content — it is III in the template, and
   wherever the project put it otherwise. If it names a single command that runs
   every gate, run that — it is kept in step with CI, and a hand-typed list is
   not. Otherwise run the Verification checker first, then each gate it lists:

   ```sh
   python3 .specify/scripts/check_verification.py
   ```

   A gate is never weakened to make the change pass. If a coverage floor is short,
   write the missing test — do not raise an exclusion without justifying it in
   place. If a checker budget is legitimately higher, read the rows before pinning
   it, and say which you accepted.

6. **Close the spec out.** Only once the gates pass:
   - If the spec is `Draft` and every requirement now names a test or carries a
     reasoned `—`, set `**Status:** Accepted`. A Draft is exempt from the
     checker's unproven budget, so a spec left at Draft after its feature shipped
     is a gap nothing will ever report. Re-run the checker afterwards — Accepted
     is where an unexplained `—` starts to fail.
   - Make the spec's row in the `specs/README.md` index say the same status, and
     add the row if the spec is new and missing.
   - If this project keeps a feature list or spec count elsewhere (a README
     table, a changelog), update it or say that you did not.

7. **Report honestly.** Which tasks are done, which are not, and why. If anything
   was left incomplete, record it where this project tracks that (`task.md`, an
   issue, the spec's Open questions) — an omission is worse than an admission.

8. **Do not commit or push.** Auto-commit is off by design; commits and pushes need
   explicit approval every time.
