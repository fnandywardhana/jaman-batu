# jaman-batu

Congratulations, you've found the skill that exists because engineers cannot, under any
circumstances, explain a bug to a human without saying "race condition," "webhook," or "it's a
caching issue" and then walking away like that clarified anything.

`jaman-batu` is a [Claude Code](https://claude.com/claude-code) skill that takes your beautifully
incomprehensible technical explanation (the bug report, the incident postmortem, the error log you
copy-pasted straight from the terminal) and turns it into something a stakeholder can read without
Slacking you "wait so is it fixed or not?" four times.

The name means "Stone Age" in Indonesian, as in "explain it like you're talking to someone from the
Stone Age." It's just a codename, not a personality. The output doesn't grunt or wield a club. It
stays professional enough to paste straight into an actual status update, because unlike some of
our incident reports, it needs to survive contact with an executive.

## What it does

Feed it technical text, get back four sections, because apparently that's what it takes for
"impact: unknown" to stop being an acceptable stakeholder update:

1. **What Happened**: the incident, minus the jargon you definitely didn't mean to leave in
2. **Impact**: who's affected and how, instead of the ever-popular "some users, somehow"
3. **What We're Doing**: the fix, described as something other than "we're looking into it"
4. **Status / ETA**: where things stand, without inventing a date to make the ticket look closed

Each section defaults to a couple of plain sentences. It only turns into a bullet list when there's
genuinely more than one thing to say, like two separate fixes under What We're Doing, so stakeholders
who skim get something to skim without the whole update looking like a template a bot filled out.

Key technical terms survive the translation, with a quick plain-language gloss the first time they
show up, because stakeholders occasionally need to repeat the term to someone else on the technical
side, and "the thing with the cache" doesn't hold up in a meeting.

If your input is too vague to fill in Impact or Status/ETA, the skill will actually ask you instead
of guessing. And if you genuinely don't know yet, it writes **TBC** instead of fabricating a date
that will absolutely come back to haunt you in the next standup.

Output language follows whatever language you typed the command in, not the language of your error
log. Your stack trace is in English no matter what you speak, and that's not a hint about who
you're writing for.

## Install

```bash
cp -r jaman-batu ~/.claude/skills/jaman-batu
```

Or, for those of us who like our skills symlinked for reasons that felt important at 2am:

```bash
cp -r jaman-batu ~/.agents/skills/jaman-batu
ln -s ../../.agents/skills/jaman-batu ~/.claude/skills/jaman-batu
```

## Usage

Slash-command only. It will not spring to life just because you sighed and typed "can someone
explain this bug in normal words" into the chat. You have to actually invoke it, like an adult.

```
/jaman-batu Payment webhook occasionally drops events during peak traffic because the message
queue consumer times out before acking, causing duplicate charge retries.
```

Full behavior spec and a worked example live in [SKILL.md](./SKILL.md), for anyone who reads
documentation before opening an issue about it.

## License

MIT. Yes, you can steal this. Please do. Fewer people writing "TL;DR: it's complicated" in an
incident channel is a win for everyone.
