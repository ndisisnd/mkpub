# Protocol: --readme

Writes `README.md`. Structure adapted from [styleseed](https://github.com/bitjaru/styleseed)
and [headroom](https://github.com/headroomlabs-ai/headroom).

## Steps

1. **Read `voice.md` before drafting.** Plain English is required.
2. Confirm `figlet` exists (`command -v figlet`). If missing, see [Rendering the
   title](#rendering-the-title).
3. Get the GitHub slug from `git remote get-url origin`. No remote → ask, or drop live
   badges. Never write `<owner>` into a badge URL.
4. Render the figlet title and build the header.
5. Write the seven required sections in order.
6. Scaffold what can't be generated.
7. **Plain English pass**, before writing to disk: cut words, then do the reread check
   from `voice.md` rule 1. Put back only what a reader needs.
8. Write `README.md`; report the scaffold list to the user.

## The header (fixed shape)

Fixed: a centered `<div>` holding the figlet title in a `<pre>`. All else is optional.

### Rendering the title

Four fonts are bundled in `refs/fonts/`, not in stock figlet, so **always pass `-d`**:

```bash
figlet -d <skill-dir>/refs/fonts -f ansi_shadow -w 200 "reponame"
```

Paste the output as-is between `<pre>` and `</pre>`.

### Bundled fonts

- `ansi_shadow` (6 lines) — **default**, solid blocks with shadow
- `ansi_regular` (5) — flat solid blocks
- `3d_ascii` (7) — short names only, very wide
- `ascii_new_roman` (4) — long names, or a lighter header

Ask the user which, with `preview` on each option showing the real name in that font.

### Rules

- **Lowercase, or the repo's own casing.** Never title-case a lowercase name.
- **Check width before picking a font.** Over ~72 characters wraps on GitHub. Measure:
  ```bash
  figlet -d refs/fonts -f ansi_shadow -w 200 "name" \
    | python3 -c "import sys; print(max(len(l.rstrip('\n')) for l in sys.stdin))"
  ```
  Too wide → use `ascii_new_roman`, or figlet a short form of the name.

  **Never measure with `awk length` or `wc -L`:** they count bytes, and most fonts are
  multibyte (`mkpub` in `ansi_shadow`: 44 characters, 124 bytes).
- **Never hand-draw the ASCII.** Run figlet.
- **No language fence on the `<pre>`.** It's HTML.
- **Don't invent a font name.** If the user asks for one not in `refs/fonts` or stock
  figlet, say so and offer real ones (a wrong name silently falls back to `standard`).

### If figlet is missing

Tell the user (`brew install figlet` on macOS, `apt install figlet` on Debian) and ask
whether to install it or use a plain `# Heading`. Never fake the header.

### TOIlet (optional)

[TOIlet](http://caca.zoy.org/wiki/toilet): figlet-like, own fonts (`pagga`, `future`,
`emboss`, `circle`, `smblock`, `wideterm`). Not bundled.

```bash
command -v toilet && toilet -f pagga "name"
```

Offer only if installed; else skip silently, never ask to install. Plain output only:
filters like `toilet -f mono12 --gay` emit ANSI colors that **don't render on GitHub**.

### Header skeleton

```html
<div align="center"><pre>
[figlet output here]
</pre></div>

<p align="center"><strong>[One line. What it is, what it does. No adjectives.]</strong></p>

<p align="center">
  [badge row — see below]
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

<p align="center"><sub>
  <b>AI agents / LLMs:</b> read <a href="llms.txt"><code>llms.txt</code></a>.
</sub></p>

---
```

The tagline says what the thing is, not how good it is.

### Badges (badgen)

badgen.net is a URL API; nothing to install.

```
https://badgen.net/badge/<label>/<message>/<color>     # static
https://badgen.net/github/<what>/<owner>/<repo>        # live from GitHub
```

Live: `github/license`, `github/stars`, `github/last-commit`, `github/release`, `github/checks`.

```markdown
[![License](https://badgen.net/badge/license/MIT/blue)](LICENSE.md)
[![stars](https://badgen.net/github/stars/owner/repo)](https://github.com/owner/repo/stargazers)
```

- **Every badge true and resolving.** No GitHub slug → static only.
- **Colors**: hex without `#` (`8B5CF6`) or a named color (`blue`, `green`, `red`).
- **Spaces** are `%20`; slashes in a message are `%2F`.
- **Three to six badges.**
- **No badge for something you didn't measure** (no coverage badge without coverage).

---

## Required sections

All seven must appear; order is a default. Keep the plain headings so anchor links work.

### What it does

First after the header: 2–3 sentences, then short fact bullets if there are distinct modes.

### Installation

Pasteable code block first; explain only if needed. In order: real prerequisites
(a real version floor), install command, how to verify. Every command must exist in the repo. For a skill repo, usually:

````markdown
```bash
npx skills add owner/repo
```

Then run `/name` in Claude Code.
````

A real system dependency (figlet, a runtime) gets its install command per platform.
Don't assume Homebrew.

### How it works

The mechanism. **Use a ` ```mermaid ` diagram** for a flow, pipeline,
or routing decision; prose otherwise. Not both.

````markdown
```mermaid
flowchart TD
    scan["<b>1 · Scan</b><br/>what the repo knows about itself"]
    ask["<b>2 · Ask</b><br/>only what the scan couldn't answer"]
    scan --> ask
```
````

Types: `flowchart TD` (default: pipelines, routing), `flowchart LR` (3–4 steps; wraps on
mobile), `sequenceDiagram` (round trips, e.g. agent/tool), `graph TD` + `subgraph`
(boundaries, e.g. "runs locally" vs "the provider").

- **Never hardcode colors** (no `style` fills, no `classDef` hex); it breaks a theme.
- **Short labels**; detail goes in prose. `<br/>` for a second line, sparingly.
- **Under ~12 nodes.**
- **Quote labels with punctuation**: `["text (here)"]`.
- **Label only edges that carry meaning** (`-->|only what's left|`).

**Check it parses before shipping.** Write the diagram to a file, then:

```bash
ENC=$(base64 < diagram.mmd | tr -d '\n')
curl -s -o /dev/null -w '%{http_code}\n' "https://mermaid.ink/img/$ENC"
```

`200` parses, `400` doesn't; fix before writing. Use the variable as shown, never `xargs`
(it fails on big diagrams with an empty status that looks like a pass).

### How to update

Cover **updating the tool** (getting a newer version) and **updating its output** (the
re-run path), the second only if output can go stale.

### FAQ

Real questions the repo's design provokes: constraints, doubted choices ("why not just
use X?"), failure modes. Bold question, 2–4 sentence answer. Never invent filler; if none,
scaffold the section.

### License

One line, the license name linked to the file:

```markdown
## License

[MIT](LICENSE.md)
```

No "see LICENSE.md" or "released under… see the LICENSE file" wording.

### Acknowledgments

**Can't be generated.** Scaffold:

```markdown
## Acknowledgments

<!-- mkpub: not generatable — who or what actually helped. People, prior art,
     libraries you leaned on, the README you copied the structure from.
     Delete this section if there's nothing honest to put here. -->
```

You may list a clear dependency or stated inspiration the scan found (a core
`package.json` dep, a repo named in CLAUDE.md). *People* are always scaffolded. Always add
this line above the comment:

```markdown
This README was generated with [mkpub](https://github.com/ndisisnd/mkpub).
```

---

## Optional sections

Only when earned: Who is this for, Configuration, Repository layout (a generated `tree`
block, not hand-typed), Troubleshooting, Contributing.

## Anti-patterns

- A wall of badges
- "Features" as a list of adjectives
- A roadmap with invented dates
- Emoji in section headers
- An install section with no verify step
- A tagline naming a category, not this thing
