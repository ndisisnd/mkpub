# Protocol: --llms

Writes `llms.txt` at the repo root.

## Steps

1. List real entry points: files an agent must read to use or change the project.
2. Resolve the GitHub slug; links are absolute when a remote exists (see [Links](#links)).
3. Write the file in the format below.
4. Add the llms.txt pointer to the README header if `--readme` ran or `README.md` exists.

## What it is

An index ([spec](https://llmstxt.org)) for an agent new to the repo: what this is, what to read, what to skip. Not a README, sitemap, or docs. If the agent still can't pick a file and greps the repo, it failed; every line must narrow the search.

## Format

Markdown, in this order. H1 and blockquote are the only required parts.

```markdown
# Project Name

> One sentence. What this is and what it does.

Two or three sentences of orientation an agent can't get from the file tree —
the mental model, the one constraint that isn't obvious from reading the code.

## Docs

- [README](README.md): what it does, install, how it works
- [Skill definition](.claude/skills/name/SKILL.md): the router — start here to modify behavior

## Reference

- [Voice rules](.claude/skills/name/refs/voice.md): prose constraints for generated output

## Optional

- [License](LICENSE.md): MIT
```

## Link line

`- [Title](url): description`. The description says whether the file is worth opening.

> ✅ `- [SKILL.md](.claude/skills/mkpub/SKILL.md): mode router — dispatches to refs/protocol-*.md`
> ❌ `- [SKILL.md](.claude/skills/mkpub/SKILL.md): the skill file`

## Sections

- **Docs**: the primary path.
- **Reference**: deeper, read on demand.
- **Optional**: agents drop it first. License, changelog, contributing go here.

Skip empty sections. Three good links beat twelve.

## Links

**With a GitHub remote**, use absolute raw URLs (relative paths fail over HTTP):

```
https://raw.githubusercontent.com/<owner>/<repo>/main/README.md
```

**Without one**, use repo-relative paths and note the file is local-only.

Either way, **verify every path exists before writing it**, with `ls` or `find`, not memory. A dead link is worse than none.

## Scale

Under 40 lines for most repos. Longer than the README isn't an index.

Suggest `llms-full.txt` (all docs in one blob) only if the repo already has substantial prose docs; never scaffold an empty one.
