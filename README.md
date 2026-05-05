# The Peter Steinberger Skill — Vibe-Build Agents

> A comprehensive Claude Code skill for builders who want to ship **agents, not chatbots** — the OpenClaw way.

Distilled from Peter Steinberger's TED talk on OpenClaw — the fastest-growing open-source agent project, called by Jensen Huang "the operating system for personal AI." This skill encodes the philosophy, principles, anti-patterns, and forcing questions that turn a polished chatbot into a thing that improvises, narrates itself, wakes itself up, and feels alive.

> "The bottleneck is no longer typing. It's thinking." — Peter Steinberger

---

## What this skill gives you

When you're building anything agentic, this skill brings the OpenClaw playbook directly into your Claude Code session:

| Situation | What you get |
| --- | --- |
| Starting a new agent project | The 10 forcing questions before you write a line of code |
| Choosing chatbot vs agent architecture | The line in the sand: *can the agent improvise around missing capabilities?* |
| Stuck on a demo that doesn't convey "wow" | The Holy Shit Moment Test (with the 9-second Marrakesh story) |
| Reviewing an existing prototype | A diagnostic to tell if you've shipped a chatbot in disguise |
| Latency feels slow but you can't tell why | Principle #1: latency collapse *is* the product |
| Agent feels like a tool, not a friend | Principle #2: self-narration as primary UX |
| Wondering whether to ship reckless or safe | Principle #9: the unsafe version creates the market (with the legal/medical/finance carve-out) |
| Worried about model/vendor lock-in | Principle #10: open-source-forever as platform-risk insurance (Peter learned this the hard way) |

---

## The 10 Steinberger Principles (TL;DR)

1. **Latency collapse is the product** — measure intent → outcome time
2. **Self-narration is primary UX** — stream reasoning, not spinners
3. **Capability discovery > capability declaration** — give the agent the env, not a tool registry
4. **Heartbeat is the phase change** — proactive beats reactive
5. **Resilience by default** — supervisor + persistent state on day one
6. **Sandbox first, scale never** — Mac mini "Castle," not your laptop
7. **Demos can't show agency — make people experience it** — public trial path
8. **Surprise as a feature** — open-ended affordances, not minimized surface
9. **The unsafe version creates the market** — pick: reckless founder or sanitizer
10. **Open-source forever as moat** — the only license that survives a hostile vendor

Full rationale, anti-patterns, and how-to-apply notes for each principle are in [`SKILL.md`](./SKILL.md).

---

## Install in 30 seconds

```bash
git clone https://github.com/sboghossian/peter-steinberger-claude-skill.git \
  ~/.claude/skills/peter-steinberger
```

That's it. Restart Claude Code. The skill auto-loads.

---

## How to use it

Once installed, just talk to Claude normally. The skill triggers automatically when you're working on agent architecture, agent UX, or shipping decisions for agentic products.

You can also invoke it explicitly:

```
/peter-steinberger
```

Or paste this into any Claude Code conversation:

> Apply the Peter Steinberger skill to my agent project. Run the 10 forcing questions. Tell me which principles I'm violating, and what the holy shit moment should be. Don't be polite about it.

---

## Who this is for

- Builders shipping their first agent and not sure if it's "agentic enough"
- Founders deciding between chatbot UX and agent UX
- Engineers tired of pre-declaring every tool the model needs
- Anyone whose demo videos don't convey what their product actually does
- Burned-out builders looking for the part where it stops feeling like plumbing

If you're shipping in **regulated domains** (legal, medical, financial advice), apply the philosophy but invert principle #9 — be the sanitizer, not the reckless founder. The skill explicitly carves out this case.

---

## Source

- Peter Steinberger's TED talk on OpenClaw (2026): https://www.ted.com/talks/peter_steinberger_openclaw
- OpenClaw Foundation (open-source forever): mascot is a lobster 🦞

---

## License

MIT. Same spirit as OpenClaw itself.

---

## Credits

- **Peter Steinberger** — for the talk, OpenClaw, the lobster, and the line about thinking being the bottleneck
- **Distilled and packaged by** [@sboghossian](https://github.com/sboghossian) (Stephane, building [HAQQ Legal AI](https://haqq.ai))

---

🦞 *The lobster is loose, and it's not going back into the tank.*
