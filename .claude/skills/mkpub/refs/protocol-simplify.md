# Protocol: --simplify

Rewrites README prose in fewer, simpler words. Not `--update` (fixes drifted facts); run
one at a time.

## Steps

1. **Find files.** Root `README.md` plus other `README*.md`, skipping `node_modules`,
   `.git`, `dist`, `.venv` and vendored folders. None? Say so and stop.
2. **Read `refs/voice.md`.** Rule 1 (Plain English) is the standard.
3. **Rewrite each file.** Simplest words, cut hard.
4. **Reread as a stranger.** Lost? Put back only the words needed.
5. **Preview, then ask.** Write nothing yet. Show before-and-after per file, then one
   `AskUserQuestion` call (one question per file): approve or decline.
6. **Write only approved files.** Leave declined ones alone. Report changes.

## What stays as is

Only prose changes. Never touch: the figlet header and centered HTML, badges, code blocks
and inline commands, links and targets, version numbers, `<!-- mkpub:... -->` markers and
scaffold comments. If a rewrite would change a fact, keep the original. Never add facts.

## Already simple

Already plain and short? Say so and skip. No cosmetic edits.
