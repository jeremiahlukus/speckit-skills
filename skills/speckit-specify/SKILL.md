---
name: speckit-specify
description: Specify a change before building it — either by amending the existing spec that owns the area, or by creating a new numbered spec. Use when starting any change to behaviour under spec-driven development, or when the user asks to write a spec, specify a feature, add a requirement, or begin the speckit loop.
argument-hint: "Describe the change you want to specify"
user-invocable: true
disable-model-invocation: false
---

# Speckit Specify

## User Input

```text
$ARGUMENTS
```

The text the user typed after `/speckit-specify` **is** the description of the
change. Do not ask them to repeat it unless the command was empty.

## Prerequisite

If `.specify/` does not exist, this repo is not set up. Stop and say so — run
`/speckit-init` first. Do not improvise a `specs/` layout; the whole point is that
every repo using this workflow looks the same.

## Outline

0. **Is this native or infrastructure configuration?** A plist key, a manifest
   entry, a Gradle line, a Terraform variable, an entitlement, a CI job, an icon.
   Those need a spec *more* than Dart or TypeScript does, because no test observes
   them and they fail silently — or by email, hours later. If the change can only
   be verified by building and looking, it needs a spec.

1. **Decide: amend or new. Do this before anything touches git.**
   `specs/README.md` is the index; read it, then read the spec that looks closest.

   - **Amend** when an existing spec already owns the area. Most changes to a
     mature codebase are this. Requirement IDs are permanent so that related
     requirements stay findable together, and that only works if a new rule about
     sync lands in the sync spec.
   - **New** when no spec owns the area, or the change is a feature with its own
     context, non-goals and design.

   Say which you chose and why, in one line, before continuing. If it is a real
   toss-up, pick amend — a requirement is easy to move into a new spec later and
   a spec number is not easy to take back.

   No number is allocated and no branch is created until this is settled. A
   number spent on something that turned out to be an amendment is a hole in the
   sequence forever.

### Path A — amend an existing spec

2. **Point the loop at it.** Write the owning spec's directory to
   `.specify/feature.json`:

   ```json
   { "feature_directory": "specs/<NNNN>-<slug>" }
   ```

   Do **not** run the number allocator. If you are on the default branch, create
   a working branch named for the spec being amended —
   `git checkout -b <NNNN>-<short-name>` — otherwise stay where you are.

3. **Add the requirements** to that spec's `## Requirements` table.
   - The ID is the next number after the highest that spec has **ever** used.
     Never renumber, never reuse, never insert in the middle.
   - If the change *replaces* existing behaviour rather than adding to it, retire
     the old requirement the way the constitution says to (marked superseded,
     still in the table) and add the new one beside it. Do not rewrite the old
     row into the new meaning: a commit or test that cites it would then be
     citing something it never proved.
   - Record **why** in the spec, next to where it keeps that kind of note. The
     reason a requirement arrived late is usually the most useful thing about it.

4. **Add a Verification row for each**, reading
   `— *(pending: lands with this change)*`. Never name a test that does not exist
   yet. In an `Accepted` spec that row puts the checker over budget until the test
   is written and named — that is the failing half of red-green, and it is
   intended. Do not raise the budget to get past it.

5. **Size it, and say what comes next.**
   - **Small** — no new seam, dependency, data shape, or trade-off worth
     recording. Skip `/speckit-plan` and `/speckit-tasks`: the pending rows *are*
     the task list. Go straight to `/speckit-implement`.
   - **Larger** — a design decision is being made. Run `/speckit-plan`, which
     appends a dated section to the existing `plan.md` rather than rewriting it.

### Path B — a new spec

2. **Generate a short name** (2-4 words), action-noun where possible
   (`add-dark-mode`, `fix-token-refresh`). Preserve acronyms: OAuth, API, JWT.

3. **Allocate the number and branch.** Do not pick a number by eye:

   ```sh
   bash .specify/extensions/git/scripts/bash/create-new-feature.sh \
     --json --short-name "<short-name>" "<feature description>"
   ```

   It reads the highest number across `specs/` *and* existing branches, which is
   what stops two features colliding on one number. Use the `BRANCH_NAME` it
   prints as the directory name so the spec directory and branch always match.
   Add `--timestamp` for work that should not take a number (a spike, a chore).

   If the repo has no git extension, allocate by reading `specs/` and say so.

4. **Persist the path** to `.specify/feature.json`:

   ```json
   { "feature_directory": "specs/<NNNN>-<short-name>" }
   ```

   Write the resolved path, not the literal placeholder. One feature per
   invocation.

5. **Load `.specify/memory/constitution.md`** for the principles this spec has to
   satisfy.

6. **Write `spec.md`**, following `.specify/templates/spec-template.md`. Read an
   existing spec in this repo first and match it — house format beats the stock
   one. The sections:

   - `# NNNN · Title`, then `**Status:** Draft` and `**Created:**`
   - `## Context` — the problem, and **why the obvious approach does not work**.
     That last part is what a future reader most needs.
   - `## Requirements` — a table of `| NNNN-R1 | The system MUST … |`. Every row
     individually testable. If you cannot imagine the test, the requirement is
     too vague.
   - `## Non-goals` — what a reader might reasonably expect and will not get.
   - `## Verification` — a row per requirement, `—` for anything not yet written.
     Never name a test that does not exist: that row reads as proof from then on,
     which is the one failure this table exists to prevent. While the spec is
     `Draft` a bare `—` is fine and the checker lists it without failing, so the
     spec can be pushed for review before any test exists.
   - `## Open questions` — empty is fine; fake certainty is not.

   Make informed defaults for unspecified details, and record in
   `## Open questions` which ones you guessed at.

7. **Add it to the index** in `specs/README.md`, with status `Draft`.

## Completion Report

- which path you took, and the one-line reason
- the feature directory, and the requirement IDs added
- which requirements are already provable and which are `—`
- the next command: `/speckit-plan`, or `/speckit-implement` for a small amendment

Do not commit. Commits need explicit approval.
