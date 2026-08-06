# 🛠️ AionUi AI Assistants & Skills Ecosystem

This guide is an overview of AionUi's assistants and skills system. AionUi currently ships **21 built-in professional assistants**, and you can extend them with **Skills** (Markdown packs that add focused instructions and workflows).

**[English](AI-Assistants-Ecosystem-Guide)** | [简体中文](AI-Assistants-Ecosystem-Guide-Chinese)

> 📖 For detailed configuration steps (creating, editing, Rules, picking a backend), see the **[Assistant Configuration Guide](Assistant-Configuration-Guide)**.

---

## 🎯 Concepts at a glance

- **Assistant** — A focused AI persona built on top of a backend Agent. Has a name, avatar, description, Rules (Markdown system prompt), and a set of enabled Skills.
- **Backend Agent** — The engine that actually runs (the embedded aionrs Built-in Agent, Claude Code, Codex, Gemini, Qwen, Cursor, etc.). Backend support for Rules, Skills, tools, and permissions varies by agent.
- **Skill** — A Markdown pack (`SKILL.md`) that gives the assistant extra capabilities (file format handlers, document generators, MCP tool packs, domain references). Built-in skills include `pptx`, `docx`, `xlsx`, `pdf`, `mermaid`, and more.

Skills come from three sources:

1. **Built-in** — shipped with AionUi
2. **Custom** — Skills you import or create from **Settings → Skills**
3. **Extension** — provided by external Agent extensions

---

## 🤝 Built-in Assistants

These are the presets that ship with AionUi today. The canonical catalog is maintained in [AionCore](https://github.com/iOfficeAI/AionCore/blob/main/crates/aionui-app/assets/builtin-assistants/assistants.json):

### Office & Documents
- **📊 PPT Creator** — Generate `.pptx` presentations
- **📊 Morph PPT / Morph PPT 3D** — Slide-to-slide Morph transitions, with a 3D variant
- **📐 Pitch Deck Creator** — Investor-ready pitch decks
- **📊 Dashboard Creator** — Data dashboard generation
- **📝 Word Creator** — Production-ready `.docx` documents
- **📋 Word Form Creator** — Form-style Word documents
- **📗 Excel Creator** — Spreadsheets with analysis, charts, auto-formatting
- **🎓 Academic Paper** — Structured academic papers
- **💰 Financial Model Creator** — Financial models and projections

### Generic Coworker
- **🤝 Cowork** — Autonomous task execution: file ops, document processing, workflow planning

### Creative & Visual
- **🎮 3D Game** — Single-file 3D game generation
- **🎨 UI/UX Pro Max** — Professional UI/UX design (57 styles, 95 color palettes, 56 font pairings)
- **📈 Beautiful Mermaid** — Flowcharts, sequence/state/class/ER diagrams with themes
- **📖 Story Roleplay** — Immersive roleplay with character cards & world info (SillyTavern-compatible: Tavern Card V2/V3, PNG/WebP/JSON)

### Productivity & Workflow
- **📋 Planning with Files** — Manus-style persistent Markdown planning
- **🧭 HUMAN 3.0 Coach** — Personal development coach
- **📣 Social Job Publisher** — Expand a hiring brief into a JD + images and publish to social platforms
- **🦞 moltbook** — Zero-deployment social network for AI agents
- **🔧 OpenClaw Setup** — Setup helper for OpenClaw integration
- **🧭 AionUi Butler** — Product guidance, configuration help, and troubleshooting inside AionUi

> 💡 The list grows over time. Open **Settings → Assistants** to see exactly what's available in your build.

---

## 🔧 Built-in Skills (selection)

| Skill | What it does |
|-------|--------------|
| `pptx` | PowerPoint editing via OOXML |
| `docx` | Word document editing via OOXML |
| `xlsx` | Excel/spreadsheet manipulation, formulas |
| `pdf` | PDF manipulation, splitting, form filling, image conversion |
| `mermaid` | Mermaid diagram rendering |
| `morph-ppt` | Morph slide transitions |
| `story-roleplay` | Character card + world info handling |
| `moltbook` | Agent-social-network helpers |
| `openclaw-setup` | OpenClaw connection wizard |

Plus more — open **Settings → Skills** to see the catalog available in your build.

---

## 🚀 Using assistants

### Pick one
- Open AionUi → click the assistant chip in the conversation header
- Or create a new conversation and pick from the list

### Configure (optional)
Open **Settings → Assistants** to:
- Switch the **backend Agent** (Built-in Agent, Claude Code, Codex, Gemini, Qwen, Cursor, OpenCode, Snow, …)
- Edit **Rules** (Markdown system prompt)
- Toggle **Skills** on or off
- Attach Skills already available in the Skills catalog

### Built-in vs custom
- **Built-in assistants**: name + avatar locked, but you can change description, Rules, Skills, and backend. Cannot be deleted (only disabled).
- **Custom assistants**: fully editable, including name and avatar. Created from **Settings → Assistants → Create**.

---

## 🎨 Adding custom Skills

A custom Skill is just a folder containing `SKILL.md`:

```markdown
---
name: my-skill
description: One-line description of what this skill does
---

# My Skill

Long-form usage instructions go here. Markdown only — no code execution unless
the Skill explicitly invokes a tool.
```

To add and use one:

1. Open **Settings → Skills**
2. Import an existing Skill folder or create a new Skill
3. Open **Settings → Assistants** and select the target assistant
4. Attach the Skill, then save the assistant

---

## 💡 Best practices

- **Pick the right backend** — the Built-in Agent is the most integrated starting point; external agents have their own strengths and capability boundaries.
- **Keep Rules tight** — short imperative prompts, headings + lists, concrete examples.
- **Don't over-enable Skills** — only turn on what the task actually needs.
- **Custom Skills should be focused** — one folder, one purpose.

### Multi-assistant workflows

Run different assistants in different conversations and pass artifacts between them:

- **Pitch + visuals**: Pitch Deck Creator drafts the deck → Beautiful Mermaid adds diagrams → UI/UX Pro Max suggests visual treatments
- **Hiring**: Social Job Publisher writes the JD → publishes to multiple platforms
- **Research → paper**: Cowork gathers files → Academic Paper Writer drafts the paper → Word Creator finalizes

---

## 🔗 Related guides

- [🤖 Assistant Configuration Guide](Assistant-Configuration-Guide) — full step-by-step
- [🔌 MCP Configuration Guide](MCP-Configuration-Guide) — extend assistants via MCP
- [⚙️ Multi-Agent Mode Setup](ACP-Setup) — install backend CLI agents
- [⏰ Scheduled Tasks Guide](Scheduled-Tasks-Guide) — run assistants on a schedule
- [❓ FAQ](FAQ)

---

**Need help?**
- 🐛 [Report issues](https://github.com/iOfficeAI/AionUi/issues)
- 💬 [Community discussions](https://github.com/iOfficeAI/AionUi/discussions)
- 📖 [Full documentation](Home)

*Combine assistants and Skills to automate your work.* 🛠️
