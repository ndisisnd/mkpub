# Changelog

All notable changes to this project will be documented here.

## 2026-12-21

### [16] — v1.3.0: simpler READMEs in plain English

Release notes, README and the file index now describe v1.3.0. The new `--simplify` mode, the Plain English standard and the smaller protocol files are all announced. This is phase 4, the last phase, of the v1.3.0 plan.

Spec: mkpub-v1.3.0 (.nxtup/in progress/mkpub-v1.3.0.md)

- `RELEASES.md`: Added — the v1.3.0 notes
- `README.md`: Changed
  - Changed — the release blurb now announces v1.3.0 (replaced, not stacked)
  - Added — a `--simplify` bullet in the mode list and a branch in the router diagram
- `llms.txt`: Added — an index line for `protocol-simplify.md`

### [15] — Protocol files are about a quarter smaller, so they load faster

The files mkpub reads before each task are now shorter. They give the same instructions in fewer, simpler words. Together they went from 57 KB to 40 KB. This is phase 3 of the v1.3.0 plan.

Spec: mkpub-v1.3.0 (.nxtup/in progress/mkpub-v1.3.0.md)

- `.claude/skills/mkpub/SKILL.md`: Changed — shorter intro and notes; the modes tables, hard rules and `--help` behaviour are the same, and the frontmatter is untouched
- `.claude/skills/mkpub/refs/protocol-readme.md`: Changed — rationale and repeat examples cut; every step, template and code block kept
- `.claude/skills/mkpub/refs/protocol-release.md`: Changed — rationale and repeat examples cut; three anti-patterns folded into the rules they repeated
- `.claude/skills/mkpub/refs/protocol-desc.md`, `protocol-license.md`, `protocol-llms.md`, `protocol-security.md`, `protocol-tag.md`, `protocol-update.md`, `protocol-simplify.md`, `voice.md`: Changed — filler and extra examples cut; steps, rules and cross-references kept
  - The MIT license text and all templates are unchanged

### [14] — New `--simplify` mode shrinks existing READMEs

You can now run `/mkpub --simplify` to rewrite a repo's README files in fewer, plainer words. It shows a before-and-after for each file and writes nothing until you approve. This is phase 2 of the v1.3.0 plan.

Spec: mkpub-v1.3.0 (.nxtup/in progress/mkpub-v1.3.0.md)

- `.claude/skills/mkpub/refs/protocol-simplify.md`: Added — the new protocol: find the READMEs, rewrite, reread as a stranger, preview, then write only approved files
  - Header, badges, code, links, versions and generated markers are never changed
- `.claude/skills/mkpub/SKILL.md`: Changed — `--simplify` added to the argument hint and the modes table, and noted as not part of `--init`

### [13] — READMEs are written in Plain English

mkpub now writes every README in Plain English. It picks the simplest words, cuts the word count, then rereads the result to make sure a reader can still follow it. This is phase 1 of the v1.3.0 plan.

Spec: mkpub-v1.3.0 (.nxtup/in progress/mkpub-v1.3.0.md)

- `.claude/skills/mkpub/refs/voice.md`: Changed
  - Added — a new top rule, Plain English: simple terms, fewer words, and a reread check
  - Changed — the old three rules are now rules 2 to 4, and the rule-number references match
- `.claude/skills/mkpub/refs/protocol-readme.md`: Changed — requires Plain English, and adds a Plain English pass before the README is written to disk

### [12] — Keep the planning folder out of git

The planning tool's private folder is now ignored by git, so plan files stay on this machine and never show up as changes.

- `.gitignore`: Added the `.nxtup/` line.

## 2026-12-14

### [11] — Commits follow the kermit v4 style

Every commit in this repo now follows the kermit v4 commit style. The old kermit v3 settings, which v4 no longer reads, are gone.

- `CLAUDE.md`: Added. It holds the kermit commit rule.
- `.gitignore`: Changed. The line for the old `.claude/kermit/` folder is gone.
- `.claude/kermit/`: Removed. v4 does not read `pref.json` or `state.json`.
- `.claude/settings.json`: Removed. The old kermit merge-guard hook pointed at a script v4 no longer ships.

## 2026-08-05

### [10] — Release blurb uses a more generic alert type

- `README.md`: Changed — release blurb switched from GitHub's `[!TIP]` alert to `[!NOTE]`, a more generic label than "tip"
- `.claude/skills/mkpub/refs/protocol-release.md`: Changed — template and guidance updated to reference `[!NOTE]` in place of `[!TIP]`

### [9] — Release blurb background now renders on GitHub

- `README.md`: Changed — swapped the dark HTML card for GitHub's native `> [!TIP]` alert, since inline `style` backgrounds are stripped by GitHub's sanitizer and never actually rendered on github.com
- `.claude/skills/mkpub/refs/protocol-release.md`: Changed — release-blurb template and guidance rewritten around the alert syntax
  - Removed — the "dark background is best-effort" guidance, no longer true now that the alert renders natively
  - Added — a rule against swapping alert types to chase a color, since each type still carries its own meaning to the reader
  - Removed — the tag-closing-order rule, no longer applicable without HTML tags

### [8] — Release blurbs stand out from the rest of the header

- `.claude/skills/mkpub/refs/protocol-release.md`: Changed — the blurb is now a bounded card with a rocket in the title, so it reads as a separate note rather than one more line of centered header text
  - Added — a single emoji in the title is allowed here, the one documented exception to the no-emoji voice rule
  - Added — the dark background is best-effort, since GitHub strips inline styles; the note has to read correctly without it and can't put meaning in the colour
  - Added — a tag-closing-order rule, after crossed tags shipped in this repo's own header
  - Changed — the blurb no longer requires a horizontal rule beneath the header; the card provides its own boundary
- `README.md`: Changed — mkpub's own v1.2.0 blurb now uses the card style, in place of the header rule

### [7] — Tell existing users a new version shipped, right in the README header

- `.claude/skills/mkpub/refs/protocol-release.md`: Added — the `--release` protocol: where the version comes from (release notes, then manifests, then tags, then changelog, then commits), how the update CTA is taken from the README's own install section, and the marked block that makes a re-run replace the old blurb instead of stacking a new one
- `.claude/skills/mkpub/SKILL.md`: Added — `--release` in the mode table and argument hints
  - Changed — `--init` excludes `--release`, since a first-time public repo has no newer version to announce
- `.claude/skills/mkpub/refs/protocol-update.md`: Added — a stale release blurb now counts as drift, so `--update` refreshes it
- `README.md`: Added — `--release` in the mode list
  - Changed — modes badge from 7 to 8
- `llms.txt`: Added — the new protocol in the reference index
- `.gitignore`: Added — ignore the headroom session marker and `.serena/`

## 2026-07-18

### [6] — See mkpub credited in its own README's acknowledgments

- `README.md`: Added — a line crediting mkpub itself for generating this README

### [5] — See a real example screenshot, and get automatic credit when mkpub writes your README

- `README.md`: Added — an example screenshot in the how-it-works section
  - Changed — trimmed the how-it-works prose
- `.claude/skills/mkpub/refs/protocol-readme.md`: Added — a default Acknowledgments line crediting mkpub with a hyperlink to its repo, added to every generated README
- `.claude/skills/mkpub/refs/example.webp`: Added — the example screenshot asset

## 2026-07-17

### [4] — Read what shipped in v1.1.0 without digging through commits

- `RELEASES.md`: Added — a v1.1.0 section written for users, covering the new argument hints, `--help` mode and one-command macOS installer, plus the install-docs and ordering fixes

### [3] — Know upfront that the quickest install needs figlet separately

- `README.md`: Changed — condensed the intro, and led the install section with `npx` as the preferred path
  - Fixed — `npx` skips `figlet`, which `--readme` requires, and the trimmed section no longer said so; added the install commands for macOS and Linux
  - Fixed — typo in the opening sentence ("top write" → "to write")

### [2] — Discover mkpub's modes from the prompt, and install it globally in one command

- `.claude/skills/mkpub/SKILL.md`: Added — `argument-hint` frontmatter, so typing `/mkpub` surfaces every flag in autocomplete
  - Added — `--help` mode listing each mode with a one-line descriptor; short-circuits the scan, questions and protocol reads
  - Changed — mode tables gained a "What it does" column, making them the single source `--help` prints from
  - Fixed — `--init` row said "run each protocol below in order", which read as table order and put README first, contradicting Step 3
- `install.sh`: Added — global macOS installer; runs from a clone or curl-piped, installs figlet via Homebrew, re-runs upgrade in place
- `README.md`: Changed — document both install paths and `--help`; modes badge 6 → 7
- `llms.txt`: Changed — index `install.sh`

### [1] — Generate a repo's four public-facing docs from a scan of the repo itself

- `.claude/skills/mkpub/SKILL.md`: Added — skill entrypoint, usage flags and protocol dispatch
- `.claude/skills/mkpub/refs/protocol-readme.md`: Added — README generation with figlet header and badgen badges
- `.claude/skills/mkpub/refs/protocol-license.md`: Added — LICENSE selection and generation
- `.claude/skills/mkpub/refs/protocol-security.md`: Added — SECURITY.md disclosure policy generation
- `.claude/skills/mkpub/refs/protocol-llms.md`: Added — llms.txt generation
- `.claude/skills/mkpub/refs/protocol-desc.md`: Added — repo description protocol
- `.claude/skills/mkpub/refs/protocol-tag.md`: Added — tagging protocol
- `.claude/skills/mkpub/refs/protocol-update.md`: Added — protocol for updating existing docs in place
- `.claude/skills/mkpub/refs/voice.md`: Added — shared writing voice across all generated docs
- `.claude/skills/mkpub/refs/fonts/`: Added — figlet fonts (`3d_ascii`, `ansi_regular`, `ansi_shadow`, `ascii_new_roman`) for README headers
- `README.md`: Added — mkpub's own README, generated by the skill
- `LICENSE.md`: Added — MIT license
- `SECURITY.md`: Added — vulnerability disclosure policy
- `llms.txt`: Added — machine-readable repo summary
- `CHANGELOG.md`: Added — kermit changelog scaffold
- `RELEASES.md`: Added — kermit release-notes scaffold
- `.claude/kermit/pref.json`: Added — kermit config (flash gate mode, merge guard enabled)
- `.claude/settings.json`: Added — PreToolUse hook wiring the kermit merge-to-main guard
- `.gitignore`: Added — ignore kermit's volatile `state.json`
