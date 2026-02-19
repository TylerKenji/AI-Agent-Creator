# AI Agent Creator

A starter kit for working with GitHub Copilot agents in VS Code. This repo comes pre-loaded with agents, personas, and skills — including an **Excel/spreadsheet skill** for analyzing and processing `.xlsx`, `.csv`, and `.tsv` files at work.

---

## What's in This Repo

```
.github/
├── copilot-instructions.md        ← Rules that apply to EVERY conversation
├── agents/
│   ├── Agent-Creator.agent.md     ← Creates new agents
│   ├── Persona-Creator.agent.md   ← Creates expert personas
│   ├── Skill-Creator.agent.md     ← Creates reusable skills
│   └── personas/                  ← Expert identities agents can adopt
└── skills/
    ├── xlsx/                      ← ⭐ Excel & spreadsheet processing
    ├── docx/                      ← Word document creation
    ├── pdf/                       ← PDF reading, merging, creation
    ├── pptx/                      ← PowerPoint generation
    ├── remote-github-repo/        ← Handles vscode-vfs:// file operations
    └── skill-creator/             ← Knowledge for building new skills

vscode-ai-agents-cheatsheet.md    ← 📖 Full reference guide — start here
```

---

## Key Concepts

There are three things that control how Copilot behaves in this repo. Think of them as layers:

### 1. Copilot Instructions (always active)

The file [.github/copilot-instructions.md](.github/copilot-instructions.md) is loaded into **every** Copilot conversation automatically. It sets ground rules — how to handle file paths, when to ask questions vs. act, security practices, and documentation standards. You don't need to do anything to activate it; it's always on.

### 2. Agents (you pick one per conversation)

An **agent** is a specialist you select from the Chat panel. Each agent is defined in a `.agent.md` file inside `.github/agents/`. The file specifies:

- What tools the agent can use (file editing, terminal, web browsing, etc.)
- What workflow it follows
- What persona (expert identity) it adopts

This repo includes three **creator agents** that help you build more agents, personas, and skills. To use one, open the Chat panel (**Ctrl+Alt+I**), click the agent name in the title bar, and select the agent you want.

### 3. Skills (triggered automatically)

A **skill** is a package of domain knowledge that Copilot loads when it detects a relevant topic. Skills live in `.github/skills/<name>/SKILL.md`. You don't need to select them — they activate automatically based on what you ask.

For example, the **xlsx skill** triggers any time you mention a spreadsheet file or ask to create/read/edit one. It teaches Copilot how to use `openpyxl` to build professional Excel files with proper formatting, formulas, and color coding.

**How the layers connect:**

```
copilot-instructions.md    (always loaded — global rules)
    └── Agent                (you select — specialist behavior)
            └── Skills       (auto-triggered — domain knowledge)
```

---

## Getting Started with Excel Files

The xlsx skill is already installed. Here are things you can ask Copilot right away:

### Read & Analyze

> *"Read `#file:data.xlsx` and summarize the contents of each sheet"*

> *"Analyze `#file:sales-report.xlsx` — what are the top 10 products by revenue?"*

> *"Read `#file:export.csv` and tell me if there are any missing values or formatting issues"*

### Create New Spreadsheets

> *"Create a spreadsheet that tracks monthly expenses with columns for date, category, amount, and notes"*

> *"Take this data and create a formatted Excel file with headers, borders, and alternating row colors: [paste your data]"*

### Clean & Transform

> *"Clean up `#file:messy-export.csv` — fix the headers, remove blank rows, and save as .xlsx"*

> *"Read `#file:raw-data.xlsx`, add a summary sheet with totals by category, and save it"*

### Tips for Excel Work

| Tip | Details |
|-----|---------|
| **Reference files with `#file:`** | Type `#file:yourfile.xlsx` in the chat to point Copilot at a specific file |
| **Be specific about output** | Say what columns, formatting, or calculations you want |
| **Iterate** | Ask Copilot to adjust the output — change colors, add formulas, restructure sheets |
| **Commit first in remote repos** | If you're working in a remote GitHub repo, commit your Excel files before asking Copilot to read them |

---

## Your First Agent: A Walkthrough

The best way to learn is to build something useful. Here's a step-by-step example to create your first custom agent — tailored to admin work at a behavioral services firm.

### Step 1: Create a Persona

A persona gives your agent a specific expert identity — credentials, methodology, and tone. Start here because the agent will adopt this persona.

1. Open the Chat panel (**Ctrl+Alt+I**)
2. Make sure **Agent** mode is selected (dropdown next to the chat input)
3. Click the agent name in the title bar and select **Persona-Creator**
4. Try a prompt like:

> *"Create a persona for an experienced behavioral services administrator. They have 10+ years of experience managing operations at ABA therapy firms — scheduling, staff credentialing, billing, insurance authorizations, client intake, and compliance documentation. They're organized, detail-oriented, and familiar with common challenges in the field like high staff turnover, Medicaid billing requirements, and managing caseloads across multiple BCBAs and RBTs."*

5. The Persona-Creator will interview you with a few follow-up questions, then generate a `.md` persona file
6. Save it to `.github/agents/personas/` (e.g., `behavioral-services-admin.md`)
7. Commit the file

### Step 2: Create an Agent That Uses the Persona

Now build an agent that adopts that persona and helps with your actual work.

1. Switch to the **Agent-Creator** agent in the Chat panel
2. Try a prompt like:

> *"Create an agent called 'Admin Assistant' that helps with administrative tasks at a behavioral health services company. It should be able to read and create Excel spreadsheets, Word documents, and PDFs. It should use the behavioral-services-admin persona. Common tasks include: processing session logs, tracking staff certifications and expiration dates, generating billing summaries from session data, creating client intake packets, and formatting reports for insurance submissions."*

3. The Agent-Creator will ask clarifying questions about tools, workflow, and constraints
4. It generates a complete `.agent.md` file — save it to `.github/agents/`
5. Commit the file, and it immediately appears in your agent picker

### Ideas for Your First Agents

These are examples of agents you could build that match common admin tasks in behavioral services. Use them as starting prompts with the Agent-Creator, or adapt them to fit your workflow:

| Agent Idea | What It Could Do |
|------------|-----------------|
| **Session Log Processor** | Read exported session data from `.xlsx` or `.csv`, validate required fields (client ID, date, service code, duration, provider), flag missing entries, and produce a clean summary spreadsheet ready for billing |
| **Credential Tracker** | Maintain a spreadsheet of staff certifications (RBT, BCBA, CPR, background checks) with expiration dates, flag credentials expiring in the next 30/60/90 days, and generate reminder reports |
| **Billing Prep Assistant** | Take raw session logs and format them for insurance submission — group by client and payer, calculate total units, apply CPT codes, and output a billing-ready spreadsheet or summary document |
| **Client Intake Formatter** | Generate intake packets as Word documents with pre-filled fields from a client data spreadsheet — demographics, insurance info, consent forms checklist, and initial assessment scheduling |
| **Compliance Report Builder** | Pull data from multiple spreadsheets (session logs, staff records, incident reports) and generate a formatted monthly compliance summary for leadership review |
| **Authorization Tracker** | Track insurance authorizations by client — approved units, used units, remaining units, expiration dates — and flag clients approaching their authorization limits |

> **Tip:** Start with one agent that solves your most repetitive task. Once it's working well, you can build more. Each agent you create makes the next one easier because you'll understand the patterns.

---

## Creating More Agents & Skills

The three creator agents in this repo are your building blocks:

| Creator | Select It When You Want To... |
|---------|-------------------------------|
| **Agent-Creator** | Build a new specialist agent with tools, workflows, and constraints |
| **Persona-Creator** | Define an expert identity (credentials, methodology, tone) for an agent to adopt |
| **Skill-Creator** | Package reusable domain knowledge that auto-triggers by topic |

Each creator interviews you to understand what you need, then generates the file. You review it, save it to the right folder, commit, and it's live.

---

## Microsoft Skills Library

Microsoft maintains a growing open-source library of **developer-focused** skills at **[github.com/microsoft/skills](https://github.com/microsoft/skills)** (130+ skills, MIT licensed). Most are for Azure SDK work in Python, .NET, TypeScript, and Java — so they won't help with everyday admin tasks.

**Why it's still worth knowing about:**

- It shows how skills work at scale — good examples to learn from when building your own
- The installer (`npx skills add microsoft/skills`) lets you browse and pick individual skills without downloading everything
- A few utility skills are language-agnostic: `skill-creator`, `mcp-builder`, `github-issue-creator`
- If you ever build automations that talk to Azure or Microsoft 365 services, the library has ready-made skills for that

Browse all skills visually at [microsoft.github.io/skills](https://microsoft.github.io/skills/).

## Anthropic Skills Library (source of the document skills in this repo)

The **docx**, **pdf**, **pptx**, and **xlsx** skills already installed in this repo come from Anthropic's skills library at **[github.com/anthropics/skills](https://github.com/anthropics/skills)**. These are the same skills that power Claude's document creation capabilities. The `skill-creator` skill is also from this library.

The full Anthropic library has 16 skills. Here's what's available beyond what's already in this repo:

| Skill | What It Does | Useful for Admin Work? |
|-------|-------------|----------------------|
| **doc-coauthoring** | Structured workflow for co-authoring documentation, proposals, and specs | Yes — good for drafting policies, procedures, or reports collaboratively with the agent |
| **internal-comms** | Templates for status reports, leadership updates, newsletters, FAQs, incident reports | Yes — if you need to write internal communications |
| **brand-guidelines** | Applies brand colors and typography to artifacts | Maybe — if your firm has brand standards for documents |
| **theme-factory** | 10 pre-set visual themes for slides, docs, reports, and web pages | Maybe — gives documents a polished look |
| **frontend-design** | Creates web UI components and pages | No — developer-focused |
| **algorithmic-art** | Generative art with p5.js | No — creative/developer |
| **canvas-design** | Visual art in PNG/PDF | No — design-focused |
| **slack-gif-creator** | Animated GIFs for Slack | No — creative |
| **web-artifacts-builder** | Complex React web components | No — developer-focused |
| **webapp-testing** | Browser testing with Playwright | No — developer-focused |
| **mcp-builder** | Build MCP servers for LLM tool integration | No — developer-focused |

If you want to add any of these, copy the skill folder from the Anthropic repo into your `.github/skills/` directory and commit. The **doc-coauthoring** and **internal-comms** skills are the most likely to be useful for your work.

## Awesome GitHub Copilot (community agents, prompts & more)

**[github.com/github/awesome-copilot](https://github.com/github/awesome-copilot)** is GitHub's official community repository with 250+ contributors sharing agents, prompts, instructions, skills, and plugins for GitHub Copilot. It's the best place to browse what other people have built and get ideas.

What you'll find there:

| Resource | What It Is | How It Helps |
|----------|-----------|-------------|
| **Agents** | Pre-built specialist agents for specific workflows | Browse for inspiration or copy one that fits your work |
| **Prompts** | Reusable `.prompt.md` files for common tasks | Ready-made prompts you can drop into your repo's `.github/prompts/` folder |
| **Instructions** | Coding standards and best practices files | Examples of how to write good `copilot-instructions.md` rules |
| **Skills** | Community-contributed skills beyond Anthropic's and Microsoft's | More domain knowledge packages to learn from |
| **Plugins** | Bundled sets of agents + prompts + skills around a theme | Install a whole toolkit at once |
| **Cookbook** | Copy-paste-ready code snippets and real-world examples | Practical walkthroughs for specific Copilot features |

You don't need to install anything from it right away — just bookmark it as a reference for when you want to see how other people structure their agents and skills, or when you're looking for something pre-built that solves a specific problem.

---

## Full Reference

For detailed instructions on setup, tools, modes, MCP servers, troubleshooting, and more, see the **[VS Code AI Agents Cheat Sheet](vscode-ai-agents-cheatsheet.md)**. It covers everything from initial VS Code Insiders installation through advanced multi-tool prompts.

---

## Quick Reference

| Action | How |
|--------|-----|
| Open Chat panel | **Ctrl+Alt+I** |
| Switch agent | Click agent name in Chat title bar |
| Switch model | Click model name next to agent selector |
| Reference a file | Type `#file:filename` in chat |
| Switch to Agent mode | Dropdown next to chat input → **Agent** |
| Create new agent | Select `Agent-Creator` → describe what you need |
| See all keyboard shortcuts | **Ctrl+K Ctrl+S** |
