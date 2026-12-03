---
name: speckit-init
description: Scaffold spec-driven development into the current repo — creates .specify/ with a stack-appropriate constitution, templates, the verification checker, and the git branch/numbering extension. Use when the user asks to set up spec-driven development, add spec-kit to a repo, initialise specs, bootstrap .specify/, or says "set this repo up the way flutter_template is".
argument-hint: "Optional stack: flutter | ruby | typescript | python | swift | terraform | general"
user-invocable: true
disable-model-invocation: false
---

# Speckit Init

Bootstraps [spec-kit](https://github.com/github/spec-kit)-style spec-driven
development into the current repository, using the lean five-command workflow.

## User Input

```text
$ARGUMENTS
```

If the user named a stack, use it. Otherwise detect one.

## What this creates

```
.specify/
  memory/constitution.md      the rules — generated from the stack profile
  templates/                  spec / plan / tasks
  scripts/check_verification.py   resolves Verification tables against the code
  extensions/git/             branch creation + NNNN allocation (auto-commit OFF)
  verification.json           checker config: id pattern, name style, budgets
specs/
  README.md                   the index and the loop
.gitignore                    + .specify/feature.json and specs/*/tasks.md
```

It does **not** create skills — `/speckit-specify` and friends are installed
globally in `~/.claude/skills/` and work in any repo that has a `.specify/`.

## Outline

1. **Refuse to clobber, but do check for drift.** If `.specify/` already exists,
   do not overwrite it — someone's constitution is not yours to replace. Instead:

   ```sh
   python3 .specify/scripts/check_verification.py --version
   python3 ~/.claude/skills/speckit-init/assets/scripts/check_verification.py --version
   ```

   If the repo's copy is behind, offer to refresh **just** the checker and the
   templates, leaving `memory/constitution.md` and `verification.json` budgets
   alone. Then re-run the checker: a newer version may legitimately find more, and
   the budgets need re-pinning with `--write-budgets` after you have read the new
   rows rather than before.

   This is the drift-prevention mechanism. CI needs the script inside the repo, so
   a vendored copy is unavoidable — what is avoidable is not knowing it is stale.

2. **Detect the stack**, unless the user named one. Check the repo root for each
   profile's `detect` globs, in this order, and take the first hit:

   | Profile | Detected by |
   |---|---|
   | `flutter` | `pubspec.yaml` |
   | `ruby` | `Gemfile`, `*.gemspec` |
   | `typescript` | `package.json` |
   | `python` | `pyproject.toml`, `setup.py`, `requirements.txt` |
   | `swift` | `Package.swift`, `*.xcodeproj`, `*.xcworkspace` |
   | `terraform` | `*.tf` |
   | `general` | nothing matched |

   A repo can match several — a Flutter app with a `package.json` for tooling, or
   Terraform beside a Python lambda. **Say which you picked and why**, and offer
   the alternatives rather than silently choosing. If the answer is genuinely
   "both", `general` plus hand-written gates beats a wrong profile.

3. **Copy the assets** from this skill's `assets/` directory into `.specify/`:
   `templates/`, `scripts/check_verification.py` and `extensions/git/`. Keep
   the shell scripts executable.

   Then add two lines to `.gitignore`, unless they are already there:

   ```
   .specify/feature.json
   specs/*/tasks.md
   ```

   Both are per-checkout working state. `feature.json` records which spec the
   loop is pointed at; `tasks.md` is accurate while a change is in flight and
   fiction once it has merged. If the project already commits `tasks.md`, leave
   that line out and say so — do not untrack someone's files.

4. **Generate the constitution** from `templates/constitution-template.md`,
   substituting from the chosen profile in `assets/profiles/<id>.yml`:

   - `{{PROJECT_NAME}}` — the repo directory name, title-cased
   - `{{PROFILE_NAME}}` — the profile's `name`
   - `{{GATES}}` — the profile's `gates`, as a numbered list of real commands
   - `{{TRAPS}}` — if the profile has `traps`, a `## Traps that have already bitten`
     section listing them; otherwise omit the section entirely
   - `{{DATE}}` — today
   - `{{PLACEHOLDER_PRINCIPLE}}` — leave the heading as a prompt, do not invent
     principles the project has not agreed to

   **Verify each gate command actually runs** before writing it in as law. A
   constitution whose Principle III lists a command that errors is worse than one
   with a `TODO`, because the first PR that runs it will conclude the gates are
   broken rather than the file is wrong. If a command fails, say so and either fix
   it for this repo or mark it clearly as unverified.

   **If the project has several gates, offer one command that runs them all** —
   a script, a Makefile target, whatever the stack already uses — and name it in
   Principle III. A gate list that exists only as prose is retyped from memory,
   and the copy in someone's head is the one that drifts from CI. Offer it; do
   not invent a runner the project did not ask for.

5. **Write `.specify/verification.json`** from the profile:

   ```json
   {
     "code_root": ".",
     "requirement_pattern": "\\d{4}-R\\d+",
     "name_style": "<profile name_style>",
     "budgets": { "unresolved_paths": 0, "stale_test_names": 0,
                  "uncheckable_rows": 0, "unproven_requirements": 0 }
   }
   ```

   Set `code_root` to a relative path if the tests live in a sibling repo (a
   specs-only repo pointing at its implementation). `requirement_pattern` is
   `FR-\\d+` if the project already numbers requirements that way — match what is
   there rather than imposing `NNNN-R<n>` on existing specs.

6. **Write `specs/README.md`** — the index and the loop. If `specs/` already has
   content, add the index rather than replacing it, and set the budgets in step 7
   from reality instead of zero.

7. **Pin the budgets to reality**, not to zero:

   ```sh
   python3 .specify/scripts/check_verification.py --write-budgets
   ```

   On a fresh repo every count is 0 and it stays a hard gate. On a repo with
   existing specs the counts are whatever they are, and they become ratchets:
   lowering never fails, raising is a deliberate edit in the diff. **Do not leave
   the checker failing** — an initial state that is already red teaches everyone
   to ignore it.

8. **Report** the profile chosen, the gates written (and whether each was
   verified), the budgets pinned, and the next step: `/speckit-constitution` to
   replace the placeholder principle with the rules this project actually has.

## Notes

- **The constitution is the part that matters and the part a profile cannot write.**
  The gates are boilerplate; the principles that stop real bugs are specific to
  the project. Say this in the report — a generated constitution left unedited is
  a file nobody consults.
- Auto-commit stays off in `git-config.yml`. Do not enable it as a convenience.
- The git extension assumes `specs/NNNN-slug/`. If the project numbers specs
  differently, either adapt `create-new-feature.sh` or skip the extension and
  allocate numbers by hand — do not leave a script that allocates numbers in a
  format the repo does not use.
