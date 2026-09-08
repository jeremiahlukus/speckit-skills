---
name: speckit-plan
description: Create an implementation plan and store it in plan.md, checked against the project constitution. Use after /speckit-specify, or when the user asks to plan a spec'd feature.
argument-hint: "Optional guidance for the planning phase"
user-invocable: true
disable-model-invocation: false
---

# Speckit Plan

## User Input

```text
$ARGUMENTS
```

## Outline

1. Read `.specify/feature.json` for the feature directory.

2. **Load context**: `.specify/memory/constitution.md` and the feature's `spec.md`.
   Also read `CLAUDE.md` or `AGENTS.md` if present — a "traps that have already
   bitten" section there is a list of real bugs, and reintroducing one is the
   likeliest way a plan goes wrong.

3. **Fill Technical Context**: stack, dependencies, project structure. Mark
   unresolved unknowns `NEEDS CLARIFICATION` rather than guessing silently.

4. **Constitution Check — the gate.** Walk every principle in the constitution and
   record an explicit pass/fail for each. Not a summary: a line per principle. The
   ones that most often catch something:

   - Does every new requirement name a test, or an honest `—`?
   - Will this hold the gates in Principle III, including any coverage floor?
   - Does testing it need a network, credentials, or a paid API? If so it needs a
     seam and a fake, and that is part of the plan, not an afterthought.
   - Is any of this native or infrastructure config that no test will observe?
   - What will a fork or a future maintainer want to change here, and is that a
     seam yet?

   If a NON-NEGOTIABLE principle would be violated, revise the plan. If you cannot,
   record it under **Complexity Tracking** with what is needed, why, and which
   simpler alternative you rejected and on what grounds. Do not proceed past an
   unjustified violation.

5. **Decide whether supporting artifacts are warranted.** Most features need
   none — a spec plus a plan is the norm. Produce `research.md`, `data-model.md`,
   `contracts/` or `quickstart.md` only if the feature genuinely has a new external
   interface, an unknown worth dedicated research, or a schema worth documenting on
   its own. If not, say so in one line rather than creating empty files.

6. **Re-check the constitution** after the design decisions in step 5.

7. **Write `plan.md`**: Technical Context, Constitution Check (initial and
   post-design), Complexity Tracking if any, Project Structure, and the design
   decisions with the trade-offs you took *and the ones you rejected*. The rejected
   options are usually what stops a well-meaning simplification reintroducing a bug.

## Completion Report

- the plan path, and which supporting artifacts were produced and why
- the Constitution Check result — pass, or the justified violations
- readiness for `/speckit-tasks`
