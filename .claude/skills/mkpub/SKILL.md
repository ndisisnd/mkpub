---
name: mkpub
description: Generates and updates a repository's four public-facing docs — README.md, LICENSE.md, SECURITY.md, and llms.txt — from a scan of the repo itself. The README uses a figlet-rendered centered header and badgen badges. Use when the user says "write a README", "generate docs for this repo", "add a license", "add a security policy", "add llms.txt", "/mkpub", or asks to document a repository or skill for release.
argument-hint: "[--init] [--readme] [--license] [--security] [--llms] [--update] [--simplify] [--release] [--desc] [--tag] [--help]"
---

# mkpub

Writes a public repo's four files: `README.md`, `LICENSE.md`, `SECURITY.md`, `llms.txt`.
This file routes; instructions live in `refs/protocol-*.md`. Read only the protocols for
the modes you run.

## Modes

**Writes files:**

| Invocation | What it does | Protocol |
|---|---|---|
| `/mkpub` or `/mkpub --init` | All four files, README written last | every protocol below (Step 3) |
| `/mkpub --readme` | `README.md` — figlet header, badges, seven sections | `refs/protocol-readme.md` |
| `/mkpub --license` | `LICENSE.md` — asks which license first, never infers | `refs/protocol-license.md` |
| `/mkpub --security` | `SECURITY.md` — reporting channel and supported versions | `refs/protocol-security.md` |
| `/mkpub --llms` | `llms.txt` — an index for agents landing in the repo | `refs/protocol-llms.md` |
| `/mkpub --update` | Re-scans and refreshes only what actually drifted | `refs/protocol-update.md` |
| `/mkpub --simplify` | Rewrites README prose in fewer, plainer words — previews first, writes only on approval | `refs/protocol-simplify.md` |
| `/mkpub --release` | Adds a release blurb to the bottom of the README header | `refs/protocol-release.md` |

**Prints to the terminal only — writes nothing:**

| Invocation | What it does | Protocol |
|---|---|---|
| `/mkpub --desc` | A GitHub repo description, ready to paste | `refs/protocol-desc.md` |
| `/mkpub --tag` | GitHub topic tags, ready to paste | `refs/protocol-tag.md` |
| `/mkpub --help` | This menu | none — see below |

Flags combine: `/mkpub --readme --llms` runs both. `--init` does **not** include `--desc`,
`--tag` (no files), `--release` (nothing newer to announce) or `--simplify` (READMEs must
already exist).

`refs/voice.md` is shared; `protocol-readme.md` requires it. It does **not** apply to
`--desc` or `--tag`.

### `--help`

List every mode from both tables, one line each (invocation, then "What it does"),
writes-files modes first, no Protocol column. Close with a one-liner: flags combine, and
`/mkpub` alone means `--init`. Then stop.

`--help` short-circuits everything: no scan, questions, files or protocol reads. It wins
over any combined flag: `/mkpub --readme --help` prints the menu and writes no README.

## Hard rules

These hold in every mode.

1. **Always use AskUserQuestion for decisions.** Never guess a license, GitHub slug or
   tagline. One call, up to 4 questions.
2. **Gather context before asking.** Never ask what the repo answers.
3. **Never invent facts.** No made-up benchmarks, contributors or unverified install
   commands. Not derivable? Scaffold it.
4. **Never clobber.** Read existing files first, then merge or skip. Never overwrite.
5. **`--desc` and `--tag` never touch the filesystem.** Print and stop. Don't write the
   output, offer to, or ask where it goes. The user pastes it into GitHub.
6. **`--help` is free.** It answers from this file alone. Using a tool for it is a bug.

## Step 1 — Gather context

Every mode except `--help` starts here. Read what exists, in this order, until you can
describe the repo in two sentences:

1. `README.md`, `README.rst`, `docs/README.md` (highest signal)
2. `CLAUDE.md`, `AGENTS.md`, `.cursorrules`
3. `ARCHITECTURE.md`, `DESIGN.md`, `docs/`
4. `package.json`, `pyproject.toml`, `Cargo.toml` (name, version, deps, bin, scripts)
5. `.claude/skills/*/SKILL.md` (in a skill repo, these ARE the product)
6. `CHANGELOG.md`, `LICENSE*`, `SECURITY*`

**If none exist**, scan, then read the entry points you find:

```bash
find . -type f -not -path '*/node_modules/*' -not -path '*/.git/*' \
  -not -path '*/dist/*' -not -path '*/.venv/*' | head -100
```

Empty repo: say so and ask what the user is building. Don't invent it.

**Always collect** (for badges, install, llms.txt links, copyright):

```bash
git remote get-url origin 2>/dev/null   # owner/repo slug
git log -1 --format=%cd 2>/dev/null     # is it alive, what year
git config user.name 2>/dev/null        # copyright holder
```

## Step 2 — Ask

One `AskUserQuestion` call, up front, for everything the scan couldn't answer across all
modes you run.

Use `preview` when the choice is visual. **Render it for real before asking**: figlet the
actual repo name in each font and paste the output into `preview`.

Protocols list their questions: license (always), header font, GitHub slug if no remote,
audience.

## Step 3 — Run the protocols

Read each protocol and follow it. In `--init`, README goes last: it links to the other
three.

## Collisions

If a target file exists, read it, then:

1. **Substantive** (real prose) → ask: **merge** (keep their prose, restructure around it)
   / **replace** / **skip**.
2. **Stub** (empty, one heading, generator default) → replace it, and say so.

## Scaffolding

If a section can't be written honestly, write the heading plus an HTML comment saying what
belongs there:

```markdown
## Acknowledgments

<!-- mkpub: not generatable — who or what helped. Delete if nothing to say. -->
```

Scaffold, never fabricate: acknowledgments, benchmarks, performance numbers, testimonials,
contributor lists, roadmap dates, demo GIFs, screenshots, live URLs.

**Report every scaffold to the user when you finish.**
