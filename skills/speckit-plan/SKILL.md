---
name: speckit-plan
description: Create an implementation plan and store it in plan.md, checked against the project constitution — or, for an amended spec, append a dated section to the plan that is already there. Use after /speckit-specify, or when the user asks to plan a spec'd feature.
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

1. Read `.specify/feature.json` for the feature directory. If it is missing, ask
   which spec this plan is for rather than guessing from the branch name.

2. **Load context**: `.specify/memory/constitution.md` and the feature's `spec.md`.
   Also read `CLAUDE.md` or `AGENTS.md` if present — a "traps that have already
   bitten" section there is a list of real bugs, and reintroducing one is the
   likeliest way a plan goes wrong.

3. **New plan, or an amendment?**
   - **No `plan.md` yet** — write one from `.specify/templates/plan-template.md`.
     Read an existing `plan.md` in this repo first and match its shape; house
     format beats the template.
   - **`plan.md` already exists** — the spec is being amended. **Append** a
     section, `## Amendment — YYYY-MM-DD · <title>`, covering only what this
     change decides. Do not rewrite the existing design: it records why the code
     is the way it is, and the amendment records why it changed. If the amendment
     makes an earlier paragraph false, say so in the amendment and fix the
     paragraph — a plan that contradicts itself is worse than a long one.

4. **Design.** The decisions, each beside the requirement ID it satisfies, with
   the trade-off you took **and the ones you rejected**. The rejected options are
   usually what stops a well-meaning simplification reintroducing a bug. Mark an
   unresolved unknown `NEEDS CLARIFICATION` rather than guessing silently.

   Do not restate the stack, the directory layout, or anything else the repo
   already says about itself. A plan is the part that is not obvious from the
   code.

5. **Constitution Check — the gate.** Walk every principle in the constitution and
   record an explicit pass/fail for each. Not a summary: a line per principle. Find
   a principle by what it says, not by its number — a project that adds or
   reorders principles numbers them differently from the template. The ones that
   most often catch something:

   - Does every new requirement name a test, or an honest `—`?
   - Will this hold the gates the constitution lists, including any coverage floor?
   - Does testing it need a network, credentials, or a paid API? If so it needs a
     seam and a fake, and that is part of the plan, not an afterthought.
   - Is any of this native or infrastructure config that no test will observe?
   - What will a fork or a future maintainer want to change here, and is that a
     seam yet?

   If a NON-NEGOTIABLE principle would be violated, revise the plan. If you cannot,
   record it under **Complexity Tracking** with what is needed, why, and which
   simpler alternative you rejected and on what grounds. Do not proceed past an
   unjustified violation.

6. **Decide whether supporting artifacts are warranted.** Most features need
   none — a spec plus a plan is the norm. Produce `research.md`, `data-model.md`,
   `contracts/` or `quickstart.md` only if the feature genuinely has a new external
   interface, an unknown worth dedicated research, or a schema worth documenting on
   its own. If not, say so in one line rather than creating empty files.

7. **Re-check the constitution** after the design decisions in step 6, and record
   the result in the same table.

## Completion Report

- the plan path, whether it was written new or amended, and which supporting
  artifacts were produced and why
- the Constitution Check result — pass, or the justified violations
- readiness for `/speckit-tasks`
