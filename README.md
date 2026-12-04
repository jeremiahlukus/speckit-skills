# speckit-skills

Spec-driven development for [Claude Code](https://claude.com/claude-code): the
lean [spec-kit](https://github.com/github/spec-kit) loop, seven stack profiles,
and a checker that resolves every requirement to the test that proves it.

The last part is the point. A table mapping requirements to tests rots in the one
way you cannot see by reading it — **rename a test and the row still looks like
proof.** So a script resolves every row against the filesystem and fails when it
does not hold.

## Install

```sh
/plugin marketplace add jeremiahlukus/speckit-skills
/plugin install speckit@speckit-skills
```

One plugin, six skills. They are a single workflow — `/speckit-plan` is not much
use without `/speckit-specify` — so they install together rather than à la carte.

Then, in any repo:

```
/speckit-init
```

## The loop

| Step | Command | Produces |
|---|---|---|
| 0 | `/speckit-init` | `.specify/` — constitution, templates, checker, git extension |
| 1 | `/speckit-specify <description>` | `spec.md` — numbered requirements, and the branch |
| 2 | `/speckit-plan` | `plan.md` — the design, checked against the constitution |
| 3 | `/speckit-tasks` | `tasks.md` — ordered, tests before code, gates last |
| 4 | `/speckit-implement` | the code, ticking tasks off as it goes |

`/speckit-constitution` amends the rules, with a version bump and a propagation
check across the templates and any agent-context file.

**Most changes are amendments, and the loop is shorter for them.**
`/speckit-specify` decides *amend or new* before it allocates anything. A change
to an area a spec already owns appends requirements to that spec — next free ID,
no new number, no new directory:

| Size | Path |
|---|---|
| A requirement or two, no design decision | `/speckit-specify` → `/speckit-implement`. The new `—` rows are the task list. |
| A design decision is being made | add `/speckit-plan`, which appends a dated section to the existing `plan.md`, and `/speckit-tasks` |
| No spec owns the area | the full loop, with a new number |

`/speckit-implement` closes the spec out: it flips `Draft` to `Accepted` once
every requirement is proven, and updates the index. `tasks.md` is working state
and is git-ignored.

None of it is mandatory. A spec written by hand in the same format is a spec. The
commands exist so the parts people forget — the numbering, the Verification table,
running every gate — are not the parts you have to remember.

## Stack profiles

`/speckit-init` detects the stack and writes a constitution with that stack's real
gate commands. What varies is not just the gates but **how the language writes a
test name**, which is what the checker has to match:

| Profile | Detected by | Test names |
|---|---|---|
| `flutter` | `pubspec.yaml` | quoted — `test('…')` |
| `ruby` | `Gemfile` | quoted — `it '…'` |
| `typescript` | `package.json` | quoted — `it('…')` |
| `python` | `pyproject.toml` | identifier — `def test_x` |
| `swift` | `Package.swift` | either — `func testX` or `@Test("…")` |
| `terraform` | `*.tf` | either — `run "…"` or `func TestX` |
| `general` | nothing matched | either |

A repo can match several. The skill says which it picked and offers the
alternatives rather than choosing silently.

## The checker

```sh
python3 .specify/scripts/check_verification.py
python3 .specify/scripts/check_verification.py --write-budgets   # pin current state
```

Python, no dependencies. It fails when:

- a requirement has no Verification row, or a row names a requirement that does not exist
- a path cited in a row does not exist
- a named test is not in the file the row points at
- a row cites several tests and *any* of them is missing — every backticked name after a `›` is checked, not only the last
- an `Accepted` spec leaves a requirement at `—` with no reason
- a budget grows

A `—` in a **`Draft`** spec is listed but not counted. That is what lets a spec be
pushed for review before its tests exist; the budget starts counting when the
spec is marked `Accepted`.

**Strictness depends on the target file, not the project.** A row may point at a
test file, a CI workflow, or a rules file, and only the first has a syntax worth
demanding. Test files get the profile's name style, so a rename from `is blank` to
`is blank now` fails rather than passing as a prefix. YAML step names and prose
citations fall back to a substring, because demanding a syntax they do not have
produces false failures — and a gate that cries wolf is a gate someone switches
off.

**Budgets are ratchets.** Lowering one never fails; raising one is a deliberate
edit visible in the diff. `--write-budgets` pins the current state, which is how
you adopt this in a repo whose specs already drifted without starting red.

Config lives in `.specify/verification.json`, and supports both requirement-ID
conventions (`0002-R5` and `FR-001`), both spec layouts, and a `code_root`
pointing at a sibling repo — for a specs-only repo that documents an
implementation living elsewhere.

## Why `—` is a first-class answer

A requirement with no test yet is normal, and writing `—` with a reason is the
honest record of that. What is never acceptable is naming a test that does not
exist, because that row reads as proof from then on.

`/speckit-tasks` turns every `—` into a task. That is what closes the loop:
requirement IDs already flow *forward* into tasks, but nothing points back from a
requirement to its test once the feature has shipped, and nothing notices when
that test is renamed.

## Provenance

Original work is MIT (`LICENSE`). Files derived from `github/spec-kit` are MIT
too, and `NOTICE.md` lists exactly which ones and what changed.

Auto-commit is deliberately off in the git extension. A hook cannot ask for
approval, so it does not get to write history.
