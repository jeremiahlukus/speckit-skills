---
name: speckit-specify
description: Create a specification and store it in spec.md. Use when starting a new feature under spec-driven development, or when the user asks to write a spec, specify a feature, or begin the speckit loop.
argument-hint: "Describe the feature you want to specify"
user-invocable: true
disable-model-invocation: false
---

# Speckit Specify

## User Input

```text
$ARGUMENTS
```

The text the user typed after `/speckit-specify` **is** the feature description.
Do not ask them to repeat it unless the command was empty.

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

1. **Read the existing specs first.** `specs/README.md` is the index. If the
   feature touches an area an existing spec already owns, the change probably
   belongs *in that spec* as new requirements rather than in a new one —
   requirement IDs are permanent so that related requirements stay findable
   together.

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

   - `# NNNN · Title`, then `**Status:**` and `**Created:**`
   - `## Context` — the problem, and **why the obvious approach does not work**.
     That last part is what a future reader most needs.
   - `## Requirements` — a table of `| NNNN-R1 | The system MUST … |`. Every row
     individually testable. If you cannot imagine the test, the requirement is
     too vague.
   - `## Non-goals` — what a reader might reasonably expect and will not get.
   - `## Verification` — a row per requirement. **Write `—` for anything not yet
     written**, with a reason. Never name a test that does not exist: that row
     reads as proof from then on, which is the one failure this table exists to
     prevent. `/speckit-tasks` turns each `—` into a task.
   - `## Open questions` — empty is fine; fake certainty is not.

   Make informed defaults for unspecified details, and record in
   `## Open questions` which ones you guessed at.

## Completion Report

- the feature directory and spec path
- which requirements are already provable and which are `—`
- readiness for `/speckit-plan`

Do not commit. Commits need explicit approval.
