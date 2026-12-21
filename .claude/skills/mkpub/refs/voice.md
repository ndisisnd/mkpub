# Voice

Read before writing README prose. Four rules, in priority order. Plain English is the
standard; the others refine it.

## Scope

**README prose only.** Not `--desc`, not `--tag`: a GitHub description is a different
register (dense, clipped fragments). `protocol-desc.md` overrides this file.

Rule 4 (matter-of-fact) carries everywhere: no invented numbers, no empty intensifiers.

## 1. Plain English

The standard for every README.

- **Simple terms.** Simplest accurate word: "use", not "utilize"; "start", not
  "initialize" (unless the command is `init`).
- **Cut words.** Draft, then cut. Drop any word the sentence works without.
- **Reread check.** Before writing the README, reread the cut version as a stranger.
  Brevity must never cost understanding: if a reader would get lost, put back only the
  words needed.

> ✅ Run `/mkpub` in your repo. It writes the README for you.
> ❌ In order to utilize mkpub, it is necessary to initialize it within the repository.
> ❌ `/mkpub` → repo → README. (Too short.)

## 2. Human-readable and conversational

Full sentences, normal words, "you" for the reader. Read it out loud; if you'd never say
it, rewrite it.

> ✅ mkpub reads your repo and writes the four files.
> ❌ mkpub facilitates automated generation of repository documentation artifacts.

## 3. Not casual, not formal

- **Not casual:** no exclamation marks, emoji in prose, "Let's dive in!", rhetorical
  question headers, or jokes.
- **Not formal:** no "herein", "it should be noted that", impressive-sounding passive
  voice, or third-person self-reference.

> ✅ Badges break without a GitHub remote, so mkpub asks for the slug first.
> ❌ No remote? Annoying, right?! So we just ask. 🎯

## 4. Matter-of-fact

Say what it does. Don't sell it.

Cut intensifiers: *blazingly fast, powerful, seamless, effortless, revolutionary,
game-changing, simply, just, easily, robust, elegant, beautiful, magic*. If the claim
survives without the adjective, cut it; if not, the claim was only the adjective.

Numbers only if measured ("60% fewer tokens" needs a benchmark in the repo). Delete "much
faster".

> ✅ The font is bundled, so the header looks the same everywhere.
> ❌ The font is bundled for a seamless, blazingly fast experience.

## Structure

- **Headers** use words a reader would search: "How it works", not "Under the Hood ⚡".
- **Lead with the thing.** First sentence answers the header; context after.
- **Prose over bullets** when there's a "because". Bullets for parallel facts only.
- **Tables** for enumerable facts only; explain next to the table, not in a cell.
- **Show, then explain.** A pasteable code block, then one sentence.

## The bar

A stranger lands cold. In thirty seconds they know what this is, whether it's for them,
and what to type first. Cut anything that doesn't serve that.
