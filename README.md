# jaman-batu

A [Claude Code](https://claude.com/claude-code) skill that translates a technical issue
explanation (a bug, an incident, an error log, a root-cause note) into a narrative that a
non-technical stakeholder — a client, an executive, a business owner — can read and immediately
understand.

The name "Jaman Batu" (Indonesian for "Stone Age") is just a codename. The output stays
professional; it's written to be pasted directly into a Slack message, an email, or a status
update, not to sound primitive or jokey.

## What it does

Given a block of technical text, it rewrites it into four sections:

1. **What Happened** — a plain-language description of the issue
2. **Impact** — who or what is affected, and how
3. **What We're Doing** — the mitigation or fix in progress
4. **Status / ETA** — current status and expected resolution time

Key technical terms are kept (not stripped out), each with a short plain-language explanation the
first time it appears — stakeholders often need the exact term to relay it to other technical
teams. If the input is missing information needed for Impact or Status/ETA, the skill asks for it;
if that information genuinely isn't available yet, the section is marked **TBC** instead of being
guessed.

The output language follows the language you write the command in, not necessarily the language of
the pasted technical text.

## Install

Copy this folder into your Claude Code skills directory:

```bash
cp -r jaman-batu ~/.claude/skills/jaman-batu
```

Or, if you keep your personal skills elsewhere and symlink them in (as in this repo's origin
setup):

```bash
cp -r jaman-batu ~/.agents/skills/jaman-batu
ln -s ../../.agents/skills/jaman-batu ~/.claude/skills/jaman-batu
```

## Usage

This skill only activates via the slash command — it does not auto-trigger from natural-language
requests.

```
/jaman-batu Payment webhook occasionally drops events during peak traffic because the message
queue consumer times out before acking, causing duplicate charge retries.
```

See [SKILL.md](./SKILL.md) for the full behavior spec and a worked example.

## License

MIT
