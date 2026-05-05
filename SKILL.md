---
name: peter-steinberger
description: |
  Vibe-build agents the Peter Steinberger / OpenClaw way. A comprehensive playbook for builders who want to ship agentic software that improvises, narrates itself, wakes itself up, and feels alive — instead of polished chatbots that give up.
  Use this skill when: starting a new agent project, choosing between "chatbot" and "agent" architecture, the user says "vibe build", "ship reckless", "make it feel alive", "agent product", "lobster mode", "OpenClaw style", "Peter Steinberger", or "the bottleneck is no longer typing"; also when reviewing an agent prototype that "feels like a tool, not a friend"; when stuck on agent demoware that doesn't convey agency.
  SKIP when: working on safety-critical domains where reckless shipping causes regulated harm (legal, medical, finance) — this skill applies the philosophy but inverts the "ship unsafe first" rule for those domains.
author: distilled from Peter Steinberger's TED talk on OpenClaw (2026) and his public posts
source: https://www.ted.com/talks/peter_steinberger_openclaw
version: 1.0.0
date: 2026-05-05
user-invocable: true
---

# The Peter Steinberger Skill — Vibe-Build Agents

> "The bottleneck is no longer typing. It's thinking."
> — Peter Steinberger

This skill encodes how Peter built OpenClaw — the fastest-growing open-source agent project, mascot a lobster, called by Jensen Huang "the operating system for personal AI." It's a playbook for the post-typing era: when the boring parts are done by AI, what's left is judgment, taste, and the courage to ship before you're ready.

Use this skill to **build agents, not chatbots**. The difference is everything.

---

## Origin: the moment that defines the philosophy

Peter built a WhatsApp bot for a trip to Marrakesh. He'd added image support — that took hours. He had **not** added voice support. While walking around, he sent a voice note to the agent. It transcribed and replied in 9 seconds.

He stood there asking the agent: *how did you do that?*

The agent replied: **"The mad lad figured it out on its own."**

Then walked him through every step. Got a message with no file extension → inspected it → identified the audio format → searched for a converter → didn't have one installed → found an `OPENAI_API_KEY` in env → routed audio through Whisper → got the text → replied.

**This is the line in the sand.** Chatbots give up. Agents improvise. If your "agent" can't do that, you're shipping a chatbot.

---

## The 10 Steinberger Principles

### 1. Latency collapse is the product

The 9-second voice-message moment is not impressive because audio got transcribed. It's impressive because the gap between *intent* and *outcome* collapsed to under a coffee sip.

**Why it matters:** Users don't experience features. They experience the wait. Every second between "I want X" and "X exists" is where your agent loses against the user's attention span.

**How to apply:**
- Measure the median time from prompt to user-visible result. That's your real product KPI.
- Before adding a feature, ask: does this *add* latency or *remove* it?
- If your agent says "Working on it..." for more than 5 seconds with no streamed reasoning, you have a UX bug.

**Anti-pattern:** Roadmap-driven feature stacking. More features always slow the agent down at first; you must repay the latency debt before shipping.

---

### 2. Self-narration is the primary UX

The "mad lad" moment landed because the agent *narrated its reasoning*. Not after, not in a debug log. Mid-stream. In a voice that felt like a colleague.

**Why it matters:** Agency is invisible without narration. A function call returns a result; an agent describes what it tried, what it found, what it discarded. Without narration, your users assume it's magic — and they don't trust magic.

**How to apply:**
- Every multi-step action streams a one-line "what I'm doing now" update.
- Tone matches the user's tone. If the user writes casual, the agent writes casual. If formal, formal. Modern models know this — just tell them.
- Save the trace. Let users replay how the agent solved it.

**Anti-pattern:** Spinners. "Loading..." A single bullet-point response after 30 seconds of silence.

---

### 3. Capability discovery > capability declaration

Peter did not register a "voice transcription tool." The agent *found* the OpenAI key, *recognized* it could route through Whisper, *executed* it, *returned* the result.

**Why it matters:** A pre-declared tool registry is a ceiling on agency. Real agents have access to the machine — keys in env, files on disk, binaries in PATH, APIs reachable on the network — and figure out how to compose them at runtime.

**How to apply:**
- Give the agent a shell, a filesystem, a network. Stop pre-wrapping every capability.
- Document the *environment* (here are the env vars, here's the disk layout, here's what's installed) instead of the *tools*.
- Trust the model to compose. It's smarter than your tool registry.

**Anti-pattern:** Endless `function_calls` schemas for every micro-capability. Sandboxed JSON-RPC towers where the agent can't actually do anything new.

---

### 4. Heartbeat is the phase change

Default agent: waits for prompt. Steinberger agent: wakes itself up periodically with a `surprise me` instruction. Checks email, follows up on loose ends, pre-empts.

**Why it matters:** Reactive → proactive is the moment "tool" becomes "presence." Once an agent has its own heartbeat, it stops being software and starts being a colleague (or an intern, depending on how you wired it).

**How to apply:**
- Add a `heartbeat` loop early, even if conservative. Cron-like. 5min, 30min, 24h cadences.
- Give the agent a notion of "things I should follow up on" stored across heartbeats.
- Default prompt for unstructured ticks: `"surprise me"` — and watch what happens.

**Anti-pattern:** Pure request/response. Polling that does nothing useful. Heartbeats that always do the same scripted thing.

**Warning:** This is also the most expensive feature. Each tick costs tokens. Budget it.

---

### 5. Resilience by default

Peter went to bed assuming he'd killed the process. He hadn't — the supervisor restarted it. While he slept, 800 messages came in from a public Discord. **He didn't plan that. He'd built it that way and forgotten.**

**Why it matters:** Agents that crash silently are dead agents. Agents that always come back are present. Resilience compounds with heartbeat — together they make the agent *always there*.

**How to apply:**
- Supervisor on day one. `pm2`, `systemd`, `launchd`, whatever — the agent restarts itself.
- Idempotent action handlers. Re-execution should be safe.
- Persist all state to disk per tick. Boot from disk on restart.

**Anti-pattern:** Stateful in-memory agents that forget on crash. Manual restart workflows.

---

### 6. Sandbox first, scale never (for the prototype)

Peter's personal agent runs on a dedicated Mac mini called "The Castle." Yours should too. Not your laptop. Not prod. A box you can wipe.

**Why it matters:** A reckless agent on your daily-driver is a security incident waiting to happen. A reckless agent in a small box is a sandcastle — you can knock it down and rebuild.

**How to apply:**
- Mac mini, Raspberry Pi, $5 VPS, dedicated user account, Docker container, gVisor jail. Pick one.
- The agent has no access to anything you can't afford to lose.
- Secrets in the box are throwaway secrets. No prod keys. No personal email.

**Anti-pattern:** "I'll just give it sudo on my main laptop, what could go wrong." (Peter's first version *was* this. He doesn't recommend it.)

---

### 7. Demos can't show agency — make people experience it

> "It's almost like you have to experience an agent. It's kind of hard to explain."

Screenshots don't work. Videos barely do. The wow lives in the *latency collapse* and the *self-narration* — both invisible in static media.

**Why it matters:** If your marketing strategy is "screenshots of the chat UI," you're losing. Your competition is letting people *use* it.

**How to apply:**
- Public, low-friction trial. Discord bot, Telegram bot, hosted sandbox.
- Replays. "Watch this agent solve a real ticket in 9 seconds."
- ClawCons. Get bodies in a room with the agent. Lobster headbands optional but on-brand.

**Anti-pattern:** Hero shot of a chat bubble. Demo videos with timecuts. Carefully scripted walkthroughs that never crash.

---

### 8. Surprise as a feature

The default heartbeat prompt is `"surprise me."` Not `"check my todo list."` Not `"summarize my inbox."`

**Why it matters:** Surprise is the difference between a tool you direct and a presence you collaborate with. A surprise is also a failure mode you didn't predict — which means it's a learning signal.

**How to apply:**
- Build at least one open-ended affordance the agent can use to do *something not in its job description*.
- Read the surprises. They're product roadmap signals from the model itself.
- Don't over-constrain the system prompt. Let the agent have personality and initiative.

**Anti-pattern:** Surface-area minimization. System prompts that close off all paths except the obvious one. Treating model creativity as bugs.

---

### 9. The unsafe version creates the market

Napster → iTunes. Linux → vendor Unix. BitTorrent → Netflix. **Public Discord OpenClaw → enterprise agent platforms.** The reckless version goes viral. The sanitized version monetizes.

**Why it matters:** If you're waiting for the safe version to ship first, you're watching someone else build the brand. If you're shipping the safe version, your competition is the reckless one — and *they* set the expectations.

**How to apply:**
- Decide: are you the reckless founder or the post-scandal sanitizer? Both are valid. Pick one.
- If reckless: ship in public, with humor, with a mascot, with an open license. Be ready for the trademark letter.
- If sanitizer: watch who's reckless in your domain. The market timing is "right after their first incident."

**Anti-pattern:** Shipping a "safe" toy nobody wants to use, while the reckless founder owns the narrative.

**Caveat (important):** This rule does NOT apply to safety-critical or regulated domains. Legal AI, medical AI, financial advice — reckless versions there get clients disbarred, patients hurt, founders sued. In those domains, you *must* be the post-scandal sanitizer. Plan for the timeline accordingly.

---

### 10. Open-source forever as moat

After the trademark letter and model cutoff almost killed the project, Peter created the OpenClaw Foundation: nonprofit, open-source forever. Not because it's morally superior — because **it's the only license that survives a vendor turning hostile.**

**Why it matters:** If your project depends on a closed model + closed brand + closed deployment, your runway is one trademark letter long. Open-source-forever is platform-risk insurance.

**How to apply:**
- Permissive license from day one (MIT, Apache 2).
- Model abstraction layer — never hardcode `claude-opus-4-7` or `gpt-5`. Route through a config.
- Brand that doesn't borrow from a vendor (no animals, words, or visual cues that could collide).
- Foundation/nonprofit structure if you're playing for >5 years.

**Anti-pattern:** Closed-source agent that hardcodes one model and one vendor's animal in the logo. (Peter learned this the hard way.)

---

## The Holy Shit Moment Test

Peter's project went from "another AI demo" to viral when he had a **holy shit moment** — the voice message in Marrakesh.

Before you ship, find your moment. Run this test:

1. Use your agent for 30 minutes on something *real* (not a demo script).
2. Did the agent do something you didn't explicitly build?
3. Could you tell a 90-second story about that moment that ends with the listener asking "wait, *how*?"
4. If yes → you have a holy shit moment. Build the rest of the product around it.
5. If no → you're shipping a chatbot. Go back to principles 1–4.

**You can't ship without a holy shit moment.** The moment IS the marketing. Without it, no demo, video, or essay will convince anyone that this is more than a wrapper.

---

## Forcing questions before you start building

Before writing the first line of an agent project, answer these out loud:

1. **What's the holy shit moment going to be?** (If you can't sketch it, stop.)
2. **What's the latency target from intent to outcome?** (Pick a number. <10s is the bar.)
3. **What does self-narration sound like in this product?** (Write 3 example lines.)
4. **What does the agent have access to?** (List the env, files, network. Be specific.)
5. **What's the heartbeat cadence?** (Or are you reactive-only — and why?)
6. **What box does it run in?** (Mac mini, container, VPS. Not your laptop.)
7. **What's the supervisor strategy?** (How does it survive a crash?)
8. **What's the trial path for a stranger to experience it in 60 seconds?** (No signup walls.)
9. **Are you the reckless founder or the sanitizer?** (Pick one, then commit.)
10. **What happens when your model vendor sends a trademark letter?** (Have an answer.)

If you can't answer 7+ of these, you're not ready to start building. You're ready to *think* — which Peter would say is exactly where you should be.

---

## Anti-patterns (the chatbot trap)

You are building a chatbot, not an agent, if:

- 🚫 Your "tools" are a fixed JSON schema the model picks from
- 🚫 The agent gives up the moment something is "out of scope"
- 🚫 Latency from prompt to result is >30s and there's no streamed narration
- 🚫 You're proud of the system prompt's length
- 🚫 The agent doesn't persist anything across sessions
- 🚫 The agent never wakes itself up
- 🚫 Your demo is a screenshot of the chat UI
- 🚫 Restarting the process loses all context
- 🚫 You can't deploy a copy to a stranger in under 10 minutes
- 🚫 Your roadmap is "more tool integrations"

If 3+ apply: you're in the chatbot trap. Re-read principles 1–4.

---

## Build patterns (the agent stack)

A minimal Steinberger-style agent stack:

```
┌─────────────────────────────────────────────────┐
│ Surface (WhatsApp, Discord, Telegram, CLI, web) │
├─────────────────────────────────────────────────┤
│ Self-narration channel (streams reasoning)      │
├─────────────────────────────────────────────────┤
│ Heartbeat ticker (cron-like, "surprise me")     │
├─────────────────────────────────────────────────┤
│ Model layer (abstracted — Claude/GPT/Gemini)    │
├─────────────────────────────────────────────────┤
│ Discovery surface (env, FS, network, shell)     │
├─────────────────────────────────────────────────┤
│ Persisted state (SQLite/file — survives restart)│
├─────────────────────────────────────────────────┤
│ Supervisor (pm2/systemd/launchd — auto-restart) │
├─────────────────────────────────────────────────┤
│ Sandbox (Mac mini, container, jail)             │
└─────────────────────────────────────────────────┘
```

You can start any project at the bottom and grow up. You cannot start at the top and grow down — agents need the foundation first.

---

## When NOT to use this skill

- **Regulated domains** (legal, medical, financial advice): apply the philosophy, invert principle 9. Be the sanitizer.
- **Pure deterministic automation** (cron jobs, ETL, build pipelines): you don't need an agent. You need a script. Don't over-engineer.
- **Single-turn classification/extraction**: chatbot or function call is fine. Agency is overkill.
- **Anything mission-critical with no human in the loop and no rollback path**: heartbeats + improvisation + autonomy is a bad combination here.

---

## Forcing questions for an existing prototype

If you already have something running and want to know if it's an agent or a chatbot, ask:

1. Last time it surprised me — when was that, and what did it do?
2. Last time it improvised around a missing capability — when was that?
3. If I kill the process now and reboot, what does it remember?
4. What's the median time from my message to a useful result?
5. Has a stranger used it without me hand-holding? What did they say?
6. What does it do when I don't message it for 24 hours?

If most answers are "never" or "nothing" — you have a chatbot. Apply the principles.

---

## The closing frame

Peter's actual TED line, the one underneath everything:

> "The next breakthrough can come from anyone, any country, any cafe. When even a burnt-out founder, staring at the screen, wondering if his spark is gone, can do something like that — it's not gone. It's just waiting."

Agents don't just change what software is. They change who can build it, and they change *why* builders build. The plumbing was always the part that killed the spark. Now the plumbing is gone.

If you're building an agent and it doesn't feel like playing a video game again, you're doing it wrong.

🦞 The lobster is loose, and it's not going back into the tank.

---

## Quick-start prompt to invoke this skill

When in doubt, paste this into your conversation:

> Apply the Peter Steinberger skill to my agent project. Run the 10 forcing questions. Tell me which principles I'm violating, and what the holy shit moment should be. Don't be polite about it.
