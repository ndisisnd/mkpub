# Protocol: --desc

Writes the GitHub repo description (line under the repo name; shown in search and social cards).

## Terminal only

**Never write this to a file.** Not the README, not a scratch file, not `package.json`. Print it and stop. The user pastes it into GitHub. Don't offer to save it.

## Overrides voice.md

`refs/voice.md` governs README prose. Descriptions use the opposite register: dense, clipped; fragments are correct. For `--desc`, read this file, not `voice.md`; they conflict on purpose.

> ✅ `Library, proxy, MCP server.`
> ❌ `You can use it as a library, run it as a proxy, or connect it as an MCP server.`

## Limits

- **350 characters**, hard (GitHub truncates). Aim 180-290.
- Plain text. No markdown; links and `**bold**` show literally.
- No emoji.

## Formula

Three beats, in order.

**1. Open with the thing.** Verb-first or noun-phrase-first. No category preamble.

> ✅ `Compress tool outputs, logs, files, and RAG chunks before they reach the LLM.`
> ✅ `Design engine for Claude Code, Codex & Cursor — teaches design judgment, not just data.`
> ❌ `A powerful tool that helps you compress...`

Put a differentiator after an em-dash.

**2. Countables.** Numbers you counted, inventory you can point at.

> ✅ `74 rules, 48 components, 7 brand skins (Toss/Stripe/Linear/Notion/Raycast/Arc/Vercel), 15 /ss-* skills`

Name brands, presets, integrations in parentheses (search terms).

**Every number must be counted from the repo** (`ls`, `grep -c`, the manifest). A performance number needs a benchmark in the repo. No benchmark, no number; use inventory.

**3. Close on surfaces, hook, or license.** E.g. `Library, proxy, MCP server.` or `Stop shipping AI UI that looks generated. MIT.`

Append `MIT.` (or the real license) only if permissive is a selling point. Never append `GPL-3.0.` as a lure.

## Keywords

GitHub indexes this text. Use only ecosystems the project really touches (`MCP`, `RAG`, `Claude Code`, `Cursor`).

## Ask

Generate **three variants at different angles** and ask via `AskUserQuestion`. Put the full text and character count in each option's `preview`.

| Angle | Opens with |
|---|---|
| **Function** | What it does, verb-first. Safest default. |
| **Problem** | What's wrong without it. |
| **Inventory** | What you get; leads with countables. |

## Output

Print the chosen one in a fenced block, with the count:

````
```
Compress tool outputs, logs, files, and RAG chunks before they reach the LLM.
20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers.
Library, proxy, MCP server.
```
185 / 350 characters
````

Then say where it goes: **Repo → About → ⚙️ → Description**. Paste as one line.
