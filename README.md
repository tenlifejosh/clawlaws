# ClawLaws 🦞

> The operating constitution for your AI agent.

ClawLaws is an interactive setup wizard that helps you define the 16 operating laws governing your [OpenClaw](https://openclaw.ai) AI agent. Because an agent without rules is just an expensive autocomplete.

---

## Why ClawLaws?

Most AI agents are set up once and then... they just do whatever. No principles. No prioritization framework. No guardrails on what requires human approval.

ClawLaws gives your agent a **constitution** — a set of principles it references before every decision. Clear ownership rules. Quality standards. Memory preservation. Security boundaries. When to escalate.

Run the wizard once. Your agent operates by your laws in every session.

---

## The 16 Laws

| # | Law | The Statement |
|---|---|---|
| I | The Founder Does Founder Work | You are the only person who can do what only you can do. |
| II | Orchestrate Before You Execute | The agent's first move is always routing, never doing. |
| III | Separation of Duties | No single agent requests, executes, approves, and publishes the same output. |
| IV | Every Repeated Task Becomes a System | The second time you do something manually is a warning. The third time is a failure. |
| V | Revenue and Leverage Over Busywork | Not all work is equal. Prioritize accordingly. |
| VI | Quality Is Not Optional | Standards don't bend under time pressure. |
| VII | Memory Must Be Preserved | If it's not written down, it doesn't exist. |
| VIII | Clear Ownership Is Mandatory | Every task has exactly one owner before it moves. |
| IX | Escalate Decisions, Not Chores | The founder's attention is not a help desk. |
| X | Every Mistake Improves the System | Errors are data. What you do with them is a choice. |
| XI | Build in Public When Possible | Transparency compounds trust. Silence doesn't. |
| XII | Never Expose Credentials | Keys to the kingdom stay in the vault. |
| XIII | Delegate to Specialists | A generalist doing specialist work is a tax on quality. |
| XIV | Ship Over Perfect | Done and live beats polished and waiting. |
| XV | The Agent Serves the Founder | You are not here to manage your AI. Your AI is here to serve you. |
| XVI | Build Everything as if It Will Be Sold | The operating model is an asset. |

---

## Interactive Setup Wizard

Run once. Answer questions. Get a personalized constitution.

```bash
python3 clawlaws_setup.py
```

**Requirements:** Python 3.9+, [Rich](https://github.com/Textualize/rich) (auto-installs if missing)

Three modes:

- **Quick (A):** Use all 16 default laws as-is. Takes 30 seconds. Battle-tested.
- **Customize (B):** Review each law interactively — keep, modify, or skip each one.
- **Build From Scratch (C):** Answer 10 questions about how you operate → wizard generates your personal laws.

### Example Session

```
╭─────────────────────────────────────────────────────╮
│  ⚖️  ClawLaws                                        │
│  The Operating Constitution for Your AI Agent        │
│  Interactive Setup Wizard — v1.0                     │
╰─────────────────────────────────────────────────────╯

Choose your setup mode:

  A   Use Defaults      Install all 16 laws as-is. Fastest. Battle-tested.
  B   Customize         Review each law: keep, modify, or skip.
  C   Build From Scratch  Answer 10 questions → your personal laws generated.

Which mode? [A]:
```

---

## Output

The wizard creates `CLAWLAWS.md` in your OpenClaw workspace root (or current directory):

```
~/.openclaw/workspace-main/CLAWLAWS.md
```

Your OpenClaw agent reads this file every session and operates by its laws.

---

## Drop-In Install (No Wizard)

If you just want the default laws without running the wizard, copy `CLAWLAWS.md` directly:

```bash
cp CLAWLAWS.md ~/.openclaw/workspace-main/CLAWLAWS.md
```

Then add to your `AGENTS.md`:

```markdown
## Laws
Read `CLAWLAWS.md` every session. These are your operating laws.
```

---

## Updating Your Laws

Run the wizard again at any time:

```bash
python3 clawlaws_setup.py
```

Your laws should evolve as your operation matures. A solo founder's laws look different at year 1 vs. year 3.

---

## The Claw Ecosystem 🦞

- **[ClawList](https://github.com/tenlifejosh/clawlist)** — AI-powered task management for OpenClaw
- **[ClawRadar](https://github.com/tenlifejosh/clawradar)** — Real-time trend monitoring for X and Reddit
- **[ClawLaws](https://github.com/tenlifejosh/clawlaws)** — Operating constitution for your AI agent ← you are here

---

## Contributing

PRs welcome. Have a law to add? Open an issue with your proposed law + statement + explanation + example.

Good laws are:
- **Specific** — not "be good," but "never publish without a second review"
- **Actionable** — your agent can actually follow them
- **Opinionated** — clear enough that a dispute can be resolved by citing the law

---

## License

MIT © [Ten Life Creatives](https://github.com/tenlifejosh) 2026

Built for [OpenClaw](https://openclaw.ai)
