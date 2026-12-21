# Protocol: --release

Adds a release blurb to the bottom of the README header, telling existing users there's a
newer version and what changed.

Edits `README.md` only. It does not cut a release, tag, or write `RELEASES.md` or
`CHANGELOG.md`. It reports a release that already happened.

## Steps

1. **Read `voice.md`.** The rules apply — full sentences, no intensifiers, no emoji.
2. **Resolve the release** — version, what it does, what changed. Source order below.
3. **Resolve the CTA** — the command an existing user runs to get it, from the README's
   Installation section.
4. **Write the block** into the header, replacing any previous one.
5. **Report** the version used and its source.

No README → say so and stop. Run `/mkpub --readme` first.

## Step 2 — Resolve the release

Read in order. Stop at the first source giving a version **and** enough to describe it.
Later sources are fallbacks, not add-ons.

| # | Source | Take |
|---|---|---|
| 1 | `RELEASES.md` (also `RELEASE_NOTES.md`, `WHATSNEW.md`) | Top entry: version, summary line, bullets. Already user-facing. |
| 2 | Manifests — `package.json`, `pyproject.toml`, `Cargo.toml`, `*.gemspec`, `SKILL.md` frontmatter | `version` field. Number only — pair with source 4 for what changed. |
| 3 | Release metadata — `git tag --sort=-v:refname \| head -5`, a GitHub release, `helm/Chart.yaml`, `Dockerfile` labels, a deploy manifest | Latest tag or deployed version. Number only. |
| 4 | `CHANGELOG.md` | Top version heading and its entries. |
| 5 | `git log` since the previous tag | Last resort; needs the most rewriting. |

```bash
git tag --sort=-v:refname | head -5
git log $(git describe --tags --abbrev=0 2>/dev/null)..HEAD --oneline 2>/dev/null | head -30
```

- **Sources disagree?** Release notes beat a manifest; a manifest beats a tag. If the gap
  looks real (tag ahead of manifest, changelog entry for an untagged version), say so and
  ask which is the release. Don't average.
- **No version found** (only commits)? Ask. Never invent one.
- **Already current?** If the blurb's version matches the newest found, say so and change
  nothing.

## Step 3 — Resolve the CTA

The reader already has it installed; offer the update.

**Use the first command block under the README's `## Installation` section.** For most
projects it also upgrades. Exceptions:

- **It can't upgrade** (clones fresh, or errors if the target exists) → use the command from
  `## How to update`.
- **No Installation section** → no CTA line; link the release notes and stop. Never write
  an install command you didn't find in the repo.

One command, one line — the recommended one, even if there are several routes.

## Step 4 — The block

Goes at the **bottom of the header**: after the last centered element (the agents/llms.txt
line, or the nav row if absent) and above the first `##` body section.

If the header ends in a `---` rule, the blurb goes **above** it, never below. Don't add a
rule if there isn't one; leave the structure as you found it.

```markdown
<!-- mkpub:release v1.2.0 -->
> [!NOTE]
> **🚀 New in v1.2.0 · [one-line title — what this release does]**
>
> [What changed, and what it means for someone already using it.]
> Update with `[the CTA command]` · [Release notes](RELEASES.md)
<!-- /mkpub:release -->
```

GitHub's alert syntax renders a tinted, bordered block that other readers can skip.

- **`[!NOTE]` is fixed.** Never swap in `TIP`, `IMPORTANT`, `WARNING`, or `CAUTION` for a
  different color — each type carries meaning (`WARNING`/`CAUTION` read as something wrong).
- **One emoji, in the title, optional.** The only exception to `voice.md`'s no-emoji rule,
  and only here. `🚀` is default. No emoji elsewhere in the block, never more than one.
- **Keep the `<!-- mkpub:release vX.Y.Z -->` marker.** Later `--release` or `--update` runs
  use it to find the block and read its version.
- **Every alert body line needs its own `>`**, including the blank line after the title.
  Miss one and GitHub renders the rest outside the box.
- **Replace, never stack.** One blurb per README. Marked block exists → swap its contents.
  Unmarked hand-written note → ask before touching it.
- Drop the `Release notes` link if there's no `RELEASES.md` or `CHANGELOG.md`.
- Keep the repo's version prefix: `v1.1.1` if it tags with `v`, else `1.1.1`.

### The title line

One line, under ~10 words, saying what the release does for the reader. Not a codename,
not a commit subject. The `New in <version> · ` prefix is fixed; the whole line must fit
one line on a phone.

> ✅ `🚀 New in v1.1.1 · Generated READMEs now credit mkpub automatically`
> ❌ `🚀 New in v1.1.1 · feat(readme): add self-credit line to acknowledgments`

### The description

Two or three lines answering: what does this change for someone on the previous version?
Lead with the change, not the fact of a release.

> ✅ `Every README mkpub writes now credits the tool that generated it, so readers can find
> it. Existing files are untouched until you re-run --readme or --update.`
> ❌ `This release includes various improvements and bug fixes to enhance the user
> experience.`

Summarize the theme: three changes become one sentence, not three clauses. One change →
one sentence; don't pad.

**Never claim what you didn't read.** No performance numbers without a benchmark, no
"major release" for a patch bump, no fixes the sources don't mention.

## Not part of `--init`

A repo going public for the first time has nothing newer to announce. `--release` runs on
its own after a release; `/mkpub --readme --release` writes the README, then marks the release.

## Anti-patterns

- Announcing a release the repo has no evidence of
- Repeating the tagline instead of saying what changed
- A CTA that installs from scratch when the reader already has it
- `🚨 NEW 🚨` framing
- Growing the card past four lines
