# Third-party notices

Some of the files under `skills/speckit-init/assets/` are derived from
[github/spec-kit](https://github.com/github/spec-kit), which is MIT licensed.

```
MIT License

Copyright (c) GitHub, Inc.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Which files

Derived from spec-kit, with local changes:

| Path | Local change |
|---|---|
| `assets/extensions/git/scripts/**` | Numbering switched from tracker IDs to a four-digit sequence |
| `assets/extensions/git/git-config.yml` | `branch_numbering: sequential`; every `auto_commit` key left `false` |
| `assets/templates/{plan,tasks}-template.md` | Rewritten to the house format: requirement IDs beside each decision and task, a per-principle constitution check, and a close-out section. The stock versions assumed user stories and optional tests. |
| `assets/templates/spec-template.md` | Rewritten: numbered requirement IDs and a Verification table, which stock spec-kit does not have |

## Which files are not

Original to this repository, MIT under `LICENSE`:

- `assets/scripts/check_verification.py`
- `assets/profiles/*.yml`
- `assets/templates/constitution-template.md`, `assets/templates/specs-readme-template.md`
- every `skills/*/SKILL.md`
