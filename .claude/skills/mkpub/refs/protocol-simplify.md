# Protocol: --simplify

Rewrites the prose of existing README files in fewer, simpler words. Plain English.

`--update` refreshes facts that drifted. `--simplify` rewrites prose. Different jobs; run
one at a time.

## Steps

1. **Find the files.** `README.md` at the root, plus any other `README*.md`. Skip
   `node_modules`, `.git`, `dist`, `.venv` and other vendored folders. None found? Say so
   and stop.
2. **Read `refs/voice.md` first.** Rule 1 (Plain English) is the standard here.
3. **Rewrite each file.** Simplest words. Fewer words. Cut hard.
4. **Reread as a stranger.** Can they still follow it? If not, put back only the words
   needed. Brevity never wins over understanding.
5. **Preview, then ask.** Nothing is written yet. Show a before-and-after per file, then
   one `AskUserQuestion` call (batched, one question per file): approve or decline.
6. **Write only approved files.** Declined files stay untouched. Report what changed.

## What stays as is

Only prose changes. Never touch:

- the figlet header block and centered HTML
- badges
- code blocks and inline commands
- links and their targets
- version numbers
- generated markers (`<!-- mkpub:... -->`) and scaffold comments

If the rewrite would change a fact, keep the original wording. Never add facts.

## Already simple

If a file is already plain and short, say so and skip it. Don't make cosmetic edits.
