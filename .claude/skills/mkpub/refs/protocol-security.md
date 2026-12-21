# Protocol: --security

Writes `SECURITY.md`. GitHub reads this fixed path as the "Report a vulnerability" policy.

## Steps

1. Check for an existing `SECURITY.md`, `.github/SECURITY.md`, or `docs/SECURITY.md`.
2. Resolve a reporting channel: see [Contact](#contact).
3. Resolve supported versions from tags or the manifest: see [Supported versions](#supported-versions).
4. Write the policy.

## Purpose

Reader: someone reporting a vulnerability privately. Cut everything else. Don't invent a threat model, bug bounty, CVE process, or security team. A small repo's honest policy is four short sections.

## Contact

Must be real. In order:

1. **GitHub private vulnerability reporting** (default). Link: `https://github.com/<owner>/<repo>/security/advisories/new`
2. An email already published in the repo (`package.json` author, SECURITY file, CODE_OF_CONDUCT).
3. **Ask.** Offer private advisories (recommended), an email address, or "no private channel — public issues only."

Never guess an address. Never write `security@<project>.com` unless that mailbox exists.

Tell the user to enable private reporting in repo settings (off by default) or the link won't work.

## Supported versions

```bash
git tag --sort=-v:refname | head -5
```

Claim only support you'll honor. Unversioned project (most skill repos):

```markdown
## Supported versions

This project is distributed from `main`. Fixes land on `main`; there are no
maintained release branches. Use the latest commit.
```

Tagged project: table of version, supported ✅/❌.

## Response times

Give a window only if the user commits to one; else a best-effort sentence with no number.

## Template

```markdown
# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem. Report it privately through
[GitHub's private vulnerability reporting](https://github.com/OWNER/REPO/security/advisories/new)
— it goes straight to the maintainers and stays closed until there's a fix.

Include what you can: what the issue is, how to reproduce it, and what an attacker
could do with it. A rough report is more useful than no report.

You'll get an acknowledgment as soon as a maintainer sees it. Once a fix ships,
you'll be credited in the advisory unless you'd rather not be.

## Supported versions

[table, or the from-main sentence]

## Scope

[What the project actually touches — see below.]

## Disclosure

Report privately, and please hold off on publishing until a fix is out. Fixed issues
are published as a GitHub advisory with credit to the reporter.
```

## Scope

Tailor this one. Say what the project touches, from the scan. Two honest sentences beat a list:

> mkpub runs locally, writes files into the repo you point it at, and fetches license
> text from spdx.org. It has no server, no network listener, and no credentials. The
> realistic surface is what it writes and what it fetches.

If it has a server, credentials, or user data, say so; don't downplay.
