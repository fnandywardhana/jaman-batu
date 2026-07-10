---
name: jaman-batu
description: |
  Translates a technical issue explanation (bug, incident, error log, root-cause note) into
  a stakeholder-friendly narrative for non-technical audiences. Output follows a lightweight
  four-part structure: What Happened, Impact, What We're Doing, and Status/ETA. Preserves key
  technical terms with a brief plain-language explanation, matches the language the user typed
  the command in, and asks for clarification (marking unresolved parts as TBC) when impact or
  status is missing from the input. Slash-command only — invoke with `/jaman-batu <technical text>`.
  Do not auto-trigger this skill from natural-language requests alone.
license: MIT
compatibility: claude-code
allowed-tools:
  - AskUserQuestion
---

# Jaman Batu: Translate Technical Issues into Stakeholder Narratives

"Jaman Batu" (Stone Age) is only a codename for this skill — it does not mean the output should
sound primitive, playful, or joke-driven. The goal is to take a technical explanation of an issue
and turn it into a narrative that a non-technical stakeholder (a client, an executive, a business
owner) can read and immediately understand, while staying professional enough to send as-is in a
Slack message, email, or status update.

## When to Use

Only activate this skill when the user explicitly invokes `/jaman-batu`. Do not trigger it from a
natural-language request alone (e.g. "explain this bug simply") — that ambiguity is intentional,
so this skill stays out of the way unless explicitly called.

## Input

Free-form text describing a technical issue: a bug description, an error log, an incident summary,
a root-cause analysis, a commit/PR description, etc. There is no fixed input format — take whatever
the user pastes after the command.

## Output Language

Match the language the user used to type the `/jaman-batu` command and any surrounding instructions
— not necessarily the language of the pasted technical text. Technical text is often in English by
default regardless of the speaker's language, so it is not a reliable signal for who the narrative
is written for. If the user's instruction is in Indonesian, respond in Indonesian. If it's in
English, respond in English. And so on for any other language.

## Output Structure

Always write the narrative in four sections, in this order, as flowing prose within each section
(not technical bullet lists):

1. **What Happened** — a plain-language description of the issue, free of unexplained jargon.
2. **Impact** — who or what is affected, and how (users, transactions, a specific feature, etc.).
3. **What We're Doing** — the mitigation or fix currently in progress or planned.
4. **Status / ETA** — current status and expected resolution time, if known.

## Handling Technical Terms

Preserve key technical terms, system names, and module names verbatim — don't strip them out
entirely, since stakeholders often need the exact term to relay it to other technical teams later.
The first time a term appears, add a short plain-language explanation in parentheses or a brief
clause.

Example: "a race condition (two processes trying to update the same data at the same time) in the
authentication module"

## Handling Missing Information

If the input doesn't contain enough information to fill in **Impact** or **Status/ETA**:

1. Use `AskUserQuestion` to ask the user directly for the missing detail before writing the
   narrative.
2. If the user doesn't have that information yet, write that section as **TBC** (To Be Confirmed)
   instead of inventing a number, a scope, or a completion date.

Never guess or fabricate impact figures or resolution dates — an inaccurate stakeholder update is
worse than an honest "TBC."

## Tone

Professional and clear, as if writing a real update for a client, executive, or business
stakeholder. No stone-age flavor, no humor, no exaggerated simplification for effect — just
jargon-free, direct language.

## Example

**Invocation:**
```
/jaman-batu Payment webhook occasionally drops events during peak traffic because the message
queue consumer times out before acking, causing duplicate charge retries.
```

**Output:**

**What Happened**
During periods of high traffic, our payment webhook sometimes fails to confirm that it received a
payment event in time. The message queue consumer (the service that reads payment events and
confirms they were received) times out before it can send that confirmation, which occasionally
causes the same payment to be retried and charged more than once.

**Impact**
A small number of customers making payments during peak hours may see a duplicate charge attempt.
We haven't yet confirmed exactly how many transactions were affected — **TBC**.

**What We're Doing**
The engineering team is increasing the consumer's confirmation timeout and adding a safeguard so a
single payment event can never trigger more than one charge, even if it gets retried.

**Status / ETA**
The fix is in progress and currently being tested. Estimated completion date — **TBC**, pending
confirmation from engineering.

*(If invoked with the same technical text but the command and instructions were written in
Indonesian, the output above would be written in Indonesian instead, following the same four-part
structure.)*
