---
name: speckit-tasks
description: Create dependency-ordered implementation tasks and store them in tasks.md. Use after /speckit-plan, or when the user asks to break a spec'd feature into tasks.
argument-hint: "Optional task generation constraints"
user-invocable: true
disable-model-invocation: false
---

# Speckit Tasks

## User Input

```text
$ARGUMENTS
```

## Outline

1. Read `.specify/feature.json` for the feature directory.

2. **Load context**: `.specify/memory/constitution.md`, `spec.md`, `plan.md`.

3. **Write `tasks.md`**, dependency-ordered.
   - Checklist format: `- [ ] [T001] Description, with the file path`
   - Grouped by phase: setup, foundational, then per requirement, then polish
   - Each task names the file it touches. A task nobody can locate is a task
     nobody can finish.

4. **Derive a task from every `—` in the spec's Verification table.** Each one is a
   requirement with no test yet, so it becomes a task to write that test, naming
   the file it goes in, and then to fill the row in.

   This is what closes the loop. Requirement IDs already flow forward — the spec
   cites them, the tasks cite them, the boxes get ticked — but nothing points back
   from a requirement to the test that proves it once the feature has shipped.
   Filling the row is what makes the checker able to catch a later rename.

5. **Tests before the code they cover.** Order each requirement's test task ahead
   of its implementation task, so the test fails first and you know it runs. A test
   written after the code, passing on the first run, has proven nothing about
   itself.

6. **End with the gates**, in this order:
   - `- [ ] Update the Verification table — every requirement names a real test`
   - `- [ ] python3 .specify/scripts/check_verification.py`
   - then each gate from the constitution's Principle III, verbatim
   - `- [ ] Record anything left incomplete, plainly`

   Read the gates out of the constitution rather than assuming them. They differ
   per project, and a task list that runs the wrong command teaches people the
   list is unreliable.
