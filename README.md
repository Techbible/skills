# Techbible / ELI agent skills

![ELI agent skills — workflows for Claude Code, Cursor, and ChatGPT](./assets/banner.svg)

**Open, paste-ready agent skills from [Techbible](https://techbible.ai) and [ELI](https://eli.work).** Each folder is a self-contained workflow: copy it into your agent, start a session, and invoke by name—or paste `SKILL.md` into a chat when you want a guided experience with no install.

Use them to ship internal agents faster, measure AI spend honestly, prep company context for autonomous tools, and trim token waste in production code.

## Skills

| Skill | One line | Install |
| ----- | -------- | ------- |
| [**agent-builder**](agent-builder/) | ELI interviews you and builds three role-specific agents on whatever platform you use (tasks, GPTs, skills, projects). | Paste [`SKILL.md`](agent-builder/SKILL.md) or `/agent-builder` in Claude Code |
| [**agent-context-docs**](agent-context-docs/) | Interactive builder for the ten company context documents agents need before they touch real work. | `/agent-context-docs` or copy to `.claude/skills/` |
| [**cost-per-done**](cost-per-done/) | Weekly ledger + dashboard: **cost per task done properly**, with scale / tune / stop verdicts per workload. | See [install table](cost-per-done/README.md#install) |
| [**eli-token-optimizer**](eli-token-optimizer/) | Audit LLM call sites, rank optimizations by savings vs risk, measure cost per successful task. | [Cursor plugin](eli-token-optimizer/README.md#option-a-install-as-a-cursor-agent-plugin-recommended) or copy skill folder |

### Product pages

Some skills have a public landing page with a one-click copy button:

| Skill | Page |
| ----- | ---- |
| agent-builder | [eli.work/agent-builder](https://www.eli.work/agent-builder) |
| cost-per-done | [eli.work/cost-per-done](https://www.eli.work/cost-per-done) |

## Quick install

| Where you work | What to do |
| -------------- | ---------- |
| **Claude Code** | Copy a skill folder to `.claude/skills/<name>/` or `~/.claude/skills/<name>/`, then run `/<name>`. |
| **Cursor** | Copy to `.agents/skills/<name>/` (project) or `~/.cursor/skills/<name>/` (global). For token optimizer, use the [plugin layout](eli-token-optimizer/README.md). |
| **Claude (claude.ai)** | Zip the folder → Settings → Capabilities → Skills, or paste `SKILL.md` into project instructions. |
| **ChatGPT** | Paste `SKILL.md` into a project / custom GPT; upload any bundled HTML or references the skill mentions. |

Every skill ships a `SKILL.md` with YAML frontmatter (`name`, `description`) so agents know when to load it automatically.

## Repository layout

```
skills/
├── agent-builder/          # Guided agent factory
├── agent-context-docs/     # Ten company context docs
├── cost-per-done/          # SKILL.md + dashboard-template.html
├── eli-token-optimizer/    # Plugin wrapper + scripts/tests
├── assets/                 # README banner & brand art
└── README.md               # You are here
```

## Contributing

1. Add a directory named after the skill (`kebab-case`).
2. Include `SKILL.md` with frontmatter and a short trigger-focused `description`.
3. Add a folder `README.md` if install steps differ from the defaults above.
4. Open a PR against `main`.

## About this repo (GitHub settings)

If the repo **About** box on GitHub is empty, set it once (needs `gh auth login` locally):

```bash
gh repo edit Techbible/skills \
  --description "Open agent skills from Techbible & ELI — build agents, measure AI cost, and ship workflows for Claude Code, Cursor, and ChatGPT." \
  --homepage "https://eli.work" \
  --add-topic ai-agents --add-topic agent-skills --add-topic claude-code \
  --add-topic cursor --add-topic llm --add-topic techbible
```

Or in the GitHub UI: **Settings → General → Repository details** — use the same description, homepage, and topics.

## License

[`eli-token-optimizer`](eli-token-optimizer/) is [MIT](eli-token-optimizer/LICENSE). Other skills follow the same spirit unless a folder specifies otherwise.

---

Built by the team behind [Techbible](https://techbible.ai) and [ELI](https://eli.work). Questions or ideas: [open an issue](https://github.com/Techbible/skills/issues).