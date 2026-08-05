# Protocol: --release

Adds a release blurb to the bottom of the README header — the short note that tells
someone already using the project that there's a newer version and what changed.

It edits `README.md` and nothing else. It does not cut a release, does not tag, does not
write `RELEASES.md` or `CHANGELOG.md`. It reports a release that already happened.

## Steps

1. **Read `voice.md`.** The blurb is README prose and the rules apply — full sentences,
   no intensifiers, no emoji.
2. **Resolve the release** — version, what it does, what changed. Source order below.
3. **Resolve the CTA** — the command an existing user runs to get it. From the README's
   own Installation section.
4. **Write the block** into the header, replacing any previous one.
5. **Report** the version you used and which source you read it from.

If there's no README, say so and stop. `--release` edits a header; it doesn't create one.
Run `/mkpub --readme` first.

## Step 2 — Resolve the release

Read in this order and stop at the first source that gives you a version **and** enough
substance to describe it. Later sources are fallbacks, not supplements.

| # | Source | What you take from it |
|---|---|---|
| 1 | `RELEASES.md` (also `RELEASE_NOTES.md`, `WHATSNEW.md`) | The topmost entry — its version, its summary line, its bullets. This file is written for users already, so it needs the least translation. |
| 2 | Package manifests — `package.json`, `pyproject.toml`, `Cargo.toml`, `*.gemspec`, `SKILL.md` frontmatter | The `version` field. Authoritative for the number, silent on what changed — pair it with source 4 for the substance. |
| 3 | Deployment and release metadata — `git tag --sort=-v:refname \| head -5`, a GitHub release, `helm/Chart.yaml`, `Dockerfile` labels, a deploy manifest | The latest tag or deployed version. Same as above: a number, not a story. |
| 4 | `CHANGELOG.md` | The topmost version heading and its entries. |
| 5 | `git log` since the previous tag | Last resort. Commits are written for maintainers, so this is the source that needs the most rewriting. |

```bash
git tag --sort=-v:refname | head -5
git log $(git describe --tags --abbrev=0 2>/dev/null)..HEAD --oneline 2>/dev/null | head -30
```

**Sources disagree?** The repo's own release notes win over a manifest, and a manifest
wins over a tag. If the gap looks like a real problem — a tag ahead of the manifest, a
changelog entry for a version nobody tagged — say so and ask which is the release. Don't
average them.

**Nothing resolves a version?** No notes, no manifest, no tags, only commits. Ask for the
version rather than inventing one. `v0.1.0` guessed is worse than one question.

**Already current?** If the version in the existing blurb matches the newest one you
found, say so and change nothing. Re-running `--release` on an unchanged repo is a no-op,
not a rewrite.

## Step 3 — Resolve the CTA

The reader of a release blurb is someone who already installed the thing. The one action
worth offering them is the update.

**Take the first command block under the README's `## Installation` section** — the
preferred install path, the one the README already tells strangers to run. For most
projects that same command upgrades an existing install, which is exactly the CTA.

Two exceptions:

- **The top install command can't upgrade** (it clones into a fresh directory, or errors
  when the target exists) — use the command from `## How to update` instead, which exists
  for precisely this case.
- **There's no Installation section** — no CTA line. Link the release notes and stop.
  Never write an install command you haven't found in the repo.

One command, one line. If the project has four install routes, the blurb still gets one —
the recommended one. The Installation section is where the alternatives live.

## Step 4 — The block

Goes at the **bottom of the header**: after the last centered element (the agents/llms.txt
line, or the nav row if there isn't one) and above the first `##` section of the body. It
is the last thing in the header and the last thing before the content starts.

If the header ends in a `---` rule, the blurb goes **above** it. Never below — past the
rule you're in the body, and a release note in the body is a section, not a header note.
The card carries its own boundary, so a header that has no rule doesn't need one added;
leave the surrounding structure as you found it either way.

```html
<!-- mkpub:release v1.2.0 -->
<div style="background: #1a1a1a; padding: 12px; color: white">
<h4 align="center">
  <strong>🚀 New in v1.2.0 · [one-line title — what this release does]</strong>
</h4>

<p align="center"><sub>
  [What changed, and what it means for someone already using it.]<br/>
  [A second line if the release earns one.]<br/>
  Update with <code>[the CTA command]</code> · <a href="RELEASES.md">Release notes</a>
</sub></p>
</div>
<!-- /mkpub:release -->
```

The card is a deliberate break from the rest of the header, which is plain centered text.
The blurb is the one element on the page aimed at people who have already installed the
thing, and it has to be skippable by everyone else — a bounded block does that where
another centered paragraph wouldn't.

- **The dark background is best-effort.** GitHub's markdown sanitizer strips `style`
  attributes, so on github.com the card renders as an ordinary centered block; the styling
  shows up in editor previews and anywhere else the HTML survives. Keep the attribute —
  it costs nothing where it's stripped — but the blurb has to read correctly *without* it.
  Never put meaning in the color: no white-on-dark text that turns invisible, no
  background carrying information the words don't.
- **One emoji, in the title, optional.** This is the single exception to `voice.md`'s
  no-emoji rule, and it holds only here — the blurb is header chrome, not prose. `🚀` is
  the default. Emoji anywhere else in the block, or more than one, turns the card into a
  banner.
- The `<!-- mkpub:release vX.Y.Z -->` marker is load-bearing. It's how a later `--release`
  or `--update` finds the block to replace and how it knows which version is on the page.
- **Close the tags in the right order** — `<p align="center"><sub>` closes `</sub></p>`,
  and the wrapping `</div>` comes last. Crossed tags render fine in most previews and
  break unpredictably on GitHub, which is the worst kind of bug to ship in a header.
- **Replace, never stack.** One blurb in a README. If a marked block exists, swap its
  contents. If an unmarked one exists — a note someone hand-wrote — ask before touching it.
- Drop the `Release notes` link if there's no `RELEASES.md` or `CHANGELOG.md` to point at.
  A link to a file that doesn't exist is worse than no link.
- Keep the version prefix the repo uses. `v1.1.1` if it tags with a `v`, `1.1.1` if it
  doesn't.

### The title line

One line, under about ten words, saying what the release does for the reader. Not the
version's codename, not a commit subject.

> ✅ `🚀 New in v1.1.1 · Generated READMEs now credit mkpub automatically`
> ❌ `🚀 New in v1.1.1 · Release v1.1.1`
> ❌ `🚀 New in v1.1.1 · feat(readme): add self-credit line to acknowledgments`

The `New in <version> · ` prefix is fixed. The title is what follows the middot, and the
whole line still has to fit on one line on a phone — the card gives you a box, not more
room.

### The description

Two or three lines, and they answer one question: what does this change for someone who
already has the previous version? Lead with the change, not with the fact that a release
happened.

> ✅ `Every README mkpub writes now credits the tool that generated it, so readers can find
> it. Existing files are untouched until you re-run --readme or --update.`
> ❌ `This release includes various improvements and bug fixes to enhance the user
> experience.`

Summarize across the release. Three shipped changes become one sentence about the theme,
not three clauses joined by semicolons. If the release genuinely did one thing, one
sentence is the honest length — pad it and the whole block reads as marketing.

**Never claim what you didn't read.** No performance numbers without a benchmark, no
"major release" for a patch bump, no fixes the sources don't mention.

## Not part of `--init`

`--init` sets up a repo that's going public for the first time, and a first-time public
repo has no newer version to announce. `--release` runs on its own, after a release, and
`/mkpub --readme --release` is the combination that makes sense — write the README, then
mark the release on it.

## Anti-patterns

- A blurb for every version, stacked down the header
- Announcing a release the repo has no evidence of
- Repeating the tagline instead of saying what changed
- A CTA that installs from scratch when the reader already has it installed
- Stacking emoji, or `🚨 NEW 🚨` framing — one in the title is the whole allowance
- Styling the card so it only makes sense with the background applied, when GitHub strips it
- Growing the card past four lines — at that size it stops being a note and starts
  competing with the tagline for the reader's first thirty seconds
