# Cost per done

"How many AI seats do we need?" is the wrong first question. This skill answers: **what did it cost us to get this done properly?**

Each week the person logs finished AI tasks with three facts: usage including retries, time spent checking and fixing, and whether the result worked. ELI builds a dashboard artifact with one headline number (cost per task done properly), a split by workload (writing, code, numbers, decks, and so on), and a verdict on each workload: scale, tune, fix the checking step, or stop. The ledger is copied back into the next week's chat, so a trend builds up.

## Install

| Where | How |
|---|---|
| **Claude (claude.ai)** | Zip this folder and upload it under Settings → Capabilities → Skills. Or paste `SKILL.md` into a project's instructions and add `dashboard-template.html` as a project file. |
| **Claude Code** | Copy this folder to `.claude/skills/cost-per-done/` (or `~/.claude/skills/`) and run `/cost-per-done`. |
| **ChatGPT** | Create a project or custom GPT. Paste `SKILL.md` as the instructions and upload `dashboard-template.html` as a file. You can also paste `SKILL.md` straight into a chat. |
| **Cursor / Codex** | Copy this folder to `.agents/skills/cost-per-done/`. |

The template is optional. Without it, the assistant builds an equivalent page from the spec in `SKILL.md`.

## Files

- `SKILL.md`: the flow (launch, setup, weekly log, artifact, follow-up schedule).
- `dashboard-template.html`: a single-file dashboard with no dependencies. The assistant replaces only the `LEDGER` object. Open it in a browser to see sample data.

The card links to `https://www.eli.work/cost-per-done`. Publish that page with this prompt and a copy button.
