# Protocol: --tag

Generates GitHub repo topics: the tags under About, and the main way people find a repo.

## Terminal only

**Never write these to a file.** Print them and stop. The user pastes them into GitHub. Don't offer to save them.

## Limits

GitHub silently rejects topics that break these:

- **20 topics max.** Hit it (see below).
- **Lowercase only.** Write `claude-code`, not `Claude-Code`.
- **Letters, numbers, hyphens.** No spaces, dots, slashes, underscores. `llms-txt` is valid, `llms.txt` is not.
- **Start with a letter or number.** `-wip` is invalid.
- **50 characters each.**

## Use all 20

An empty slot is a search you miss. Fill all twenty. If you can't find 20 honest topics, revisit the categories below; don't pad with junk.

## Five categories

Draw from all five.

| Category | Examples |
|---|---|
| **Language / runtime** | `python` `typescript` `react` `nextjs` `fastapi` |
| **Domain** | `compression` `design-system` `ui-design` `documentation` |
| **Ecosystem you plug into** | `mcp` `langchain` `claude-code` `cursor` `tailwindcss` `radix-ui` |
| **Vendors** | `anthropic` `openai` |
| **Concepts people search** | `rag` `llm` `prompt-engineering` `context-window` `token-optimization` `vibe-coding` |

## Tag what you work with

Tag what the repo *works with*, not only what it's *built from* (e.g. Headroom tags `openai`, `langchain`, `cursor`).

**Never cross this line:** tag only ecosystems the repo genuinely supports. A `cursor` topic on a Claude Code-only tool costs trust. When unsure, check the repo.

## Both forms of a term

Search is literal. Where a term has a common variant, use both: `shadcn-ui` and `shadcn`; `claude-code` and `claude-skills`. Also: `readme` / `readme-generator`, `docs` / `documentation`, `ascii-art` / `figlet`. Don't double a term nobody searches.

## Ask only on a real fork

Usually derive and print. Ask via `AskUserQuestion` only when the scan leaves an ambiguity that changes the list:

- Polyglot repo, primary language unclear (`python` vs `typescript`).
- More than 20 honest candidates, and the cut is a positioning call.
- Two possible audiences.

Never ask "do you like these tags?" That's a review, not a decision.

## Output

Print space-separated:

````
```
python agent typescript compression ai proxy mcp tokens openai cursor rag fastapi llm prompt-engineering langchain anthropic context-window claude-code token-optimization context-engineering
```
20 / 20 topics
````

Then say where they go: **Repo → About → ⚙️ → Topics**.

If strong candidates lost the cut, list them under the block as runners-up, one line each on what the slot would cost.
