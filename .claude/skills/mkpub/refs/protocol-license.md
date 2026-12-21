# Protocol: --license

Writes `LICENSE.md`.

## Steps

1. **Check for an existing license:** `LICENSE`, `LICENSE.md`, `LICENSE.txt`, the
   `license` field in `package.json` / `pyproject.toml`. If one exists, read it and
   confirm; don't assume.
2. **Ask via AskUserQuestion. Always.** It's a legal choice. Never pick silently, even if
   `package.json` says `"license": "MIT"` (often a leftover default).
3. Resolve the copyright line.
4. Write the full text to `LICENSE.md`.
5. Update the README's License section and any license badge to match.

## The question

Recommendation first, labelled `(Recommended)`, by repo type:

| Repo type | Recommend | Because |
|---|---|---|
| Skill repo, library, CLI, template | **MIT** | Shortest permissive license, near-universal here |
| Patent exposure, or a corporate contributor | **Apache-2.0** | MIT's permissions plus a patent grant |
| Whole point is staying open | **GPL-3.0** | Copyleft: forks must open-source too |
| Prose, docs, design tokens, non-code | **CC BY 4.0** | A content license; software licenses fit content badly |

Offer four options. Describe each by what it lets others do, not in jargon.

> ✅ "Anyone can use, fork, and sell it; they just keep your copyright notice."

## The copyright line

Needs a year and a holder. Resolve in this order; **ask if ambiguous**:

```bash
git config user.name          # holder
git log -1 --format=%cd       # year: latest commit
git log --reverse -1 --format=%cd   # first year, for a range
```

- **Year:** current year for a new project; `2024–2026` if the repo spans years.
- **Holder:** a person's name, or the organization if org-owned. Not a username or email.
  If git config gives a handle, ask.
- Never write `<year>` or `[fullname]` placeholders into the file.

## Texts

Never paraphrase, reformat or "clean up" license text. Reproduce it exactly; only year and
holder change.

- **MIT**, **BSD-3-Clause:** write from memory; double-check the clause count and the
  all-caps warranty disclaimer.
- **Apache-2.0**, **GPL-3.0**, **MPL-2.0**, **CC BY 4.0:** fetch the canonical text:

```bash
curl -sL https://raw.githubusercontent.com/spdx/license-list-data/main/text/Apache-2.0.txt
```

Any SPDX identifier works in the URL. If the fetch fails, tell the user and link
`https://spdx.org/licenses/`. Never approximate long texts from memory.

## MIT reference

```
MIT License

Copyright (c) [year] [holder]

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

## LICENSE.md format

GitHub matches exact text. No heading, preamble or markdown above the license body. The
file holds the license and nothing else.
