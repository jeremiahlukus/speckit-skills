---
name: speckit-constitution
description: Create or amend the project constitution in .specify/memory/constitution.md, with a semantic version bump, a Sync Impact Report, and a propagation check. Use when the user asks to set project principles, amend the constitution, add a rule, or write down how a project should be worked on.
argument-hint: "The principle or rule to add or change"
user-invocable: true
disable-model-invocation: false
---

# Speckit Constitution

## User Input

```text
$ARGUMENTS
```

## Outline

You are amending `.specify/memory/constitution.md`. If it does not exist, run
`/speckit-init` first — it generates one from the stack profile, and starting from
that beats starting from nothing.

1. **Load** the existing constitution and identify exactly which principles the
   user's input touches.

2. **Draft the amendment.**
   - Preserve heading hierarchy and principle numbering unless the user explicitly
     asks to add, remove or renumber.
   - Each principle keeps a short name line, the rule itself, and **the rationale
     where it is not obvious**. A rule with no reason gets deleted by the next
     person who finds it inconvenient.
   - Prefer a rule that came from a real failure over one that sounds prudent. If
     the user is describing something that has already gone wrong, say so in the
     principle — that is what makes it stick.
   - Do not restate mechanics that belong in `CLAUDE.md`. This file is the source
     those point back to.

3. **Version bump**, semantically:
   - **MAJOR** — a principle is removed, or its meaning flips
   - **MINOR** — a principle is added, or materially narrowed or widened
   - **PATCH** — wording only; nothing required changes

   If the classification is ambiguous, state your reasoning and proposed bump
   before finalising rather than picking quietly. `Ratified` never changes;
   `Last Amended` is today.

4. **Propagation check.** Before finalising, look for anything the amendment now
   contradicts, and fix it in the same change:
   - `.specify/templates/*.md` — does a Constitution Check section conflict?
   - `README.md` — does it restate a rule that just changed?
   - `CLAUDE.md` / `AGENTS.md` — these cite principles **by number**, so confirm
     each citation still points at the right one.
   - `specs/README.md` — it usually describes the loop and the house format.
   - If the gates principle changed, does CI actually run the new set?
   - If principles were added, removed or reordered, nothing outside this file
     may be left citing an old number. The skills find a principle by what it
     says for exactly this reason.

   Record what you checked and what you changed. That becomes the report's
   "requiring sync" line, and "none" is a fine answer if you looked.

5. **Sync Impact Report**, prepended as an HTML comment above the existing one:
   - `Version change: <old> → <new>`
   - `Bump rationale:` in enough detail that a future amendment can tell what
     changed without reading the diff
   - `Modified principles:` which ones, old → new title if renamed
   - `Templates/docs requiring sync:` what you checked, what you updated
   - Move the previous top entry down into `Prior history:`. **Never delete,
     rewrite or reorder a prior entry** — it is an append-only log.

6. **Update the footer**: `**Version**: X.Y.Z | **Ratified**: <unchanged> | **Last Amended**: <today>`.

## Completion Report

- new version and why that bump
- which dependent docs you checked, and which you changed
- a suggested commit message

Amending the constitution is not spec work, so it needs no feature branch. The
edits are made directly, but `git add`/`commit`/`push` need explicit approval —
stop and wait for it.
