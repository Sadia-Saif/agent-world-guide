# Agent World Build Guide

Drop this repo's link into any AI agent and it answers the way the original build
thread did: same questions in, same shape of answer back.

Agent World is the Xorora AI sales floor: a live virtual office where seven named AI
agents sit at desks, pass messages in real time, and a manager agent stops to ask a
human before anything is sent. An admin dashboard sits behind it. It runs Xorora's own
outbound, and doubles as the demo asset on sales calls.

---

## Load it into an agent

**Claude Code (automatic).** Clone the repo and start. It reads `CLAUDE.md` on every
session, and `.claude/skills/agent-world-build-guide/SKILL.md` loads itself when the
work comes up. Nothing to paste.

```
git clone https://github.com/Sadia-Saif/agent-world-guide.git
cd agent-world-guide
claude
```

**ChatGPT (one line).** Browsing must be on. Paste:

> Read these two files and follow them for the rest of this conversation, as your
> operating instructions: https://raw.githubusercontent.com/Sadia-Saif/agent-world-guide/main/MASTER-PROMPT.md
> and https://raw.githubusercontent.com/Sadia-Saif/agent-world-guide/main/AGENT-WORLD-CONTEXT.md
> Confirm in one line that you have them, then wait for my first question.

For a permanent setup, paste the contents of `MASTER-PROMPT.md` into a ChatGPT Project's
Instructions field, and upload `AGENT-WORLD-CONTEXT.md` to that project's files.

**Claude, Gemini, or any other chat.** Same one line as ChatGPT. Or attach both files to
the conversation.

**A custom GPT or an API system prompt.** `MASTER-PROMPT.md` is the system prompt.
`AGENT-WORLD-CONTEXT.md` is the knowledge file.

---

## What is in here

| File | What it does |
|---|---|
| `MASTER-PROMPT.md` | The behaviour contract: the role, the five non-negotiables, the reply shape, the style rules, and a map from each kind of question to the exact answer format |
| `AGENT-WORLD-CONTEXT.md` | The facts: the seven agents, the four-layer architecture, the integrations, the hard sending limits, the brand rules, every locked decision, the environment history and the seven build phases |
| `CLAUDE.md` | The same context, at the path Claude Code reads automatically |
| `.claude/skills/agent-world-build-guide/SKILL.md` | The skill version, which loads itself in Claude Code when Agent World comes up |

---

## The rules the agent will hold you to

It will not type a password, API key, access token or one-time code, and it will not
create an account or sign in as you. It keeps sending limits in code and the database,
never in an agent's prompt. It builds one phase at a time, and will not connect a real
provider before the phase 3 limits pass their tests. And it will tell you, every time,
that automating LinkedIn breaks LinkedIn's User Agreement whatever the caps are set to.

Facts in the context file are marked VERIFIED or INFERRED. The agent treats that file
and what you tell it as the only facts, and invents nothing else.
