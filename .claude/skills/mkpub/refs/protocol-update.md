# Protocol: --update

Refreshes the four files against the repo. A diff, not a rewrite: the user likely edited
them by hand, so preserve that.

## Steps

1. **Check what exists.** Report the four-file status before touching anything.
2. **Read all four in full.**
3. **Re-scan the repo** (the gather step in SKILL.md).
4. **Diff claims against reality**, per file below.
5. **Apply only what drifted.** Create missing files by running their protocol.
6. **Report by file.** Nothing drifted? Say so. No cosmetic edits.

## The rule

**A claim that's still true is not rewritten**, even if you'd word it differently. Style
is not drift. Drift is a file saying something the repo no longer supports. Look for false
statements, not improvable ones.

## Per file

### README.md

Check:

- **Install commands:** still exist and work
- **Version numbers:** against manifest and tags
- **Modes, flags, commands, skills:** added, removed or renamed. Compare to the real
  definitions, not the README's own list.
- **Release blurb:** if the header has a `<!-- mkpub:release vX.Y.Z -->` block and the repo
  has released since, refresh via `refs/protocol-release.md`. Same version: leave it. No
  block: not drift, don't add one (that's `--release`).
- **File tree:** regenerate if present; don't hand-patch
- **Links:** dead internal links, moved files, renamed anchors
- **Scaffolds:** filled in? Leave it. Still empty? Leave the comment. Don't nag or fill it.

Leave prose alone unless it's now false.

### LICENSE.md

- **Copyright year:** extend the range for commits in a newer year (`2024` → `2024–2026`).
  Usually the only legitimate edit.
- **Holder:** only if clearly wrong.
- **License type:** **never change without asking** (relicensing has legal consequences).
  If the manifest's `license` field and `LICENSE.md` disagree, surface it and ask which is
  authoritative. Don't reconcile silently.

### SECURITY.md

- **Contact channel:** still resolves
- **Supported versions:** against current tags. Rots fastest.
- **Scope:** new network surface, credentials or user data since it was written? Rewrite,
  don't patch.

### llms.txt

- **Every link:** verify each path with `ls`.
- **New entry points:** new skills, refs, docs worth indexing
- **Descriptions:** still accurate

## Conflicts

The **repo is authoritative**, except for anything the user chose rather than derived:
license type, tagline, positioning, audience. If one looks wrong, ask; don't correct it.
