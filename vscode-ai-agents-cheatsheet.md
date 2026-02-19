# VS Code AI Agents — Cheat Sheet

> Quick reference for working with GitHub Copilot agents in VS Code.

---

## 1. Getting Started

### Step 1 — Install VS Code Insiders

1. Download **Visual Studio Code — Insiders** from https://code.visualstudio.com/insiders/
2. Run the installer and follow the prompts
3. Launch VS Code Insiders once installed

> **Why Insiders?** Agent mode and the latest Copilot features ship to VS Code Insiders first. The stable release may not have all capabilities covered in this guide.

### Step 2 — Sign In to GitHub with Microsoft SSO

1. Open a browser and go to: **https://github.com/enterprises/microsoft/sso**
2. Sign in with your **Microsoft credentials** (corporate account)
3. Complete any MFA prompts — this links your GitHub account to the Microsoft enterprise

### Step 3 — Create a New Repository

1. While still in the browser, go to **https://github.com/new**
2. Enter a **repository name** (e.g., `my-security-workshop`)
3. Set visibility to **Private**
4. Check **Add a README file**
5. Click **Create repository**

### Step 4 — Open VS Code and Sign In to GitHub

1. Open **VS Code Insiders**
2. Click the **Accounts** icon (person silhouette) in the bottom-left of the sidebar
3. Click **Sign in with GitHub to use GitHub Copilot**
4. A browser window opens — authorize VS Code to access your GitHub account
5. Return to VS Code when prompted

### Step 5 — Install Required Extensions

1. In VS Code Insiders, click the **Extensions** icon in the sidebar (or press **Ctrl+Shift+X**)
2. Search for **GitHub Repositories** → click **Install**
3. Search for **Microsoft Learn MCP** → click **Install**
4. **Restart VS Code Insiders** after both extensions are installed

### Step 6 — Open Your Repository

1. Press **F1** → type `Remote Repositories: Open Remote Repository...`
2. Choose **GitHub** → search for your repository name or paste the URL
3. The repo opens via `vscode-vfs://` — no local clone needed
4. When prompted, click **Yes, I trust the authors** to enable full Copilot functionality

> **Important:** You must trust the repository for agents, skills, and `copilot-instructions.md` to take effect. If you skip this, Copilot will not load repo-level configurations.

### Step 7 — Copy the Starter Files

A zip file is provided with the correct directory structure containing agents, personas, and skills. To set up your repo:

1. **Download and extract** the zip file to a temporary folder on your computer
2. The zip contains this structure:

```
.github/
├── agents/
│   └── personas/
└── skills/
    ├── docx/
    ├── pdf/
    ├── pptx/
    ├── remote-github-repo/
    ├── skill-creator/
    └── xlsx/
```

3. In VS Code, open the **Explorer** panel (Ctrl+Shift+E)
4. **Drag and drop** the `.github` folder from your file explorer into the root of your repository in the VS Code Explorer panel
5. The files appear in the Explorer but are **not yet saved to GitHub** — they exist only as pending changes
6. Open the **Source Control** panel by clicking the branch icon in the sidebar (or press **Ctrl+Shift+G**)
7. You'll see all the new files listed as changes. Type a **commit message** (e.g., "Add agents and skills starter files") in the message box
8. Click the **Commit & Push** button (✓) to save the files to your GitHub repository

> **Why do I need to commit?** In a remote GitHub repo, files are not saved automatically. The repository lives on GitHub, so you must **commit** your changes (like saving a snapshot) and **push** them to GitHub for the files to actually exist in the repo. Until you commit, the files are only visible to you locally and agents cannot access them.

> **Tip:** You can also upload files one at a time by right-clicking a folder in the Explorer panel and selecting **Upload...**. Make sure the folder structure matches exactly — agents go in `.github/agents/`, personas in `.github/agents/personas/`, and skills in `.github/skills/`.

---

## 2. Working with Markdown

All agent instructions, personas, skills, and most content in the repo are written in **Markdown** (`.md` files). Understanding the basics will help you work effectively with agents.

### Why Markdown?

- **Agents read and write it natively** — Markdown is the format agents understand best. When an agent creates a document, drafts a plan, or writes instructions, it produces Markdown by default
- **Plain text, no special software** — Unlike `.docx` or `.pptx`, Markdown files are simple text. You can read, edit, and diff them without any special tools
- **Version control friendly** — Git tracks every change line by line. You can see exactly what changed, who changed it, and when
- **Renders beautifully on GitHub** — Push a `.md` file to your repo and GitHub automatically renders it with formatting, tables, and links

### Markdown Basics

| Syntax | Result |
|--------|--------|
| `# Heading 1` | Top-level heading |
| `## Heading 2` | Section heading |
| `**bold text**` | **bold text** |
| `*italic text*` | *italic text* |
| `- bullet item` | Bullet list |
| `1. numbered item` | Numbered list |
| `[link text](URL)` | Clickable link |
| `` `inline code` `` | `inline code` |
| `> blockquote` | Indented callout |
| `| col1 | col2 |` | Table row |

> **Tip:** You don't need to memorize Markdown syntax — just ask an agent to format something and it will produce the correct Markdown for you.

### Preview Markdown in VS Code

To see how your Markdown will look when rendered:

1. Open any `.md` file in the editor
2. Press **Ctrl+Shift+V** to open a **preview tab**, or
3. Press **Ctrl+K V** (Ctrl+K, then V) to open a **side-by-side preview** — edit on the left, see the rendered result on the right

The preview updates live as you type.

---

## 3. Agent Architecture (`.github/` folder)

```
.github/
├── copilot-instructions.md          ← Global rules for ALL agents
├── agents/
│   ├── My Agent.agent.md            ← Agent definition
│   └── personas/
│       └── my-persona.md            ← Detailed expert persona
└── skills/
    └── my-skill/
        └── SKILL.md                 ← Reusable domain knowledge
```

| Component | What It Does | File |
|-----------|-------------|------|
| **copilot-instructions.md** | Global instructions injected into every agent conversation | `.github/copilot-instructions.md` |
| **Agent** | Defines a specialist with tools, scope, and behavior rules | `.github/agents/<Name>.agent.md` |
| **Persona** | Detailed expert identity (credentials, methodology, tone) that an agent loads | `.github/agents/personas/<name>.md` |
| **Skill** | Packaged domain knowledge auto-triggered by topic detection | `.github/skills/<name>/SKILL.md` |

### How They Connect

```
copilot-instructions.md (always loaded)
    └── Agent.agent.md (selected by user)
            ├── loads persona file (read at start)
            └── triggers skills (auto-detected from description)
```

---

## 4. Enabling Tools on an Agent

Tools are enabled in the **YAML front matter** of the `.agent.md` file using the `tools` key. This controls what the agent can do — file operations, terminal access, web browsing, MCP servers, etc.

### Two Ways to Configure Tools

1. **From the agent file:** Open the `.agent.md` file → click the **Configure Tools...** CodeLens that appears above the `tools:` line in the front matter
2. **From the Chat panel:** Click the **Configure Tools** button (wrench icon 🔧) in the Chat panel title bar next to the model selector

Both open the same tool picker where you can toggle tools on/off interactively.

### Basic Syntax

```yaml
---
description: 'My agent description'
tools: ['vscode', 'execute', 'read', 'edit', 'search', 'web', 'agent', 'todo']
---
```

### Three Levels of Specificity

| Level | Syntax | Example | What It Does |
|-------|--------|---------|--------------|
| **Category** | `'category'` | `'execute'` | Enables **all** tools in that category |
| **Wildcard** | `'server/*'` | `'playwright/*'` | Enables all tools from an MCP server |
| **Individual** | `'category/tool'` | `'github/create_pull_request'` | Enables one specific tool only |

### Built-in Tool Categories

| Category | What It Enables |
|----------|----------------|
| `vscode` | VS Code commands, extensions, project info |
| `execute` | Terminal, tasks, notebook cells, tests |
| `read` | Read files, terminal output, problems panel |
| `edit` | Create/edit files, directories, notebooks |
| `search` | File search, text search, codebase search, list directories |
| `web` | Fetch web pages, GitHub repo access |
| `agent` | Delegate work to sub-agents |
| `todo` | Task tracking / to-do list |

### MCP Server Tools

MCP (Model Context Protocol) servers add external tools. Enable them by server name with a wildcard or individually:

| MCP Tool Pattern | What It Enables |
|------------------|----------------|
| `'playwright/*'` | Browser automation (click, navigate, screenshot, etc.) |
| `'microsoftdocs/mcp/*'` | Microsoft Learn docs search, fetch, code samples |
| `'github/*'` | GitHub operations (issues, PRs, branches, commits) |
| `'pylance-mcp-server/*'` | Python language features (imports, syntax, environments) |
| `'workiq/*'` | Microsoft 365 Copilot — query emails, meetings, files, and other M365 data |

> **Note:** MCP servers must be available before agents can use them. You can add them by configuring `settings.json` under `mcp.servers`, or by installing VS Code extensions that bundle MCP servers (e.g., the **GitHub MCP**, **Playwright MCP**, or **Microsoft Docs MCP** extensions).

### Enabling Sub-Agent Delegation

Use the `agents` key to allow your agent to hand off tasks to other agents:

```yaml
---
tools: ['vscode', 'read', 'edit', 'search', 'agent']
agents: ['Persona-Creator', 'Skill-Creator']
---
```

### Examples

**Broad access (most agents use this):**
```yaml
tools: ['vscode', 'execute', 'read', 'agent', 'edit', 'search', 'web', 'todo']
```

**With MCP servers (e.g., web review or content writer agents):**
```yaml
tools: [vscode, execute, read, agent, edit, search, web, 'playwright/*', 'microsoftdocs/mcp/*', todo]
```

**Fine-grained control (lock down to specific tools):**
```yaml
tools: ['vscode/extensions', 'execute/runInTerminal', 'read/readFile', 'edit/createFile', 'github/create_pull_request']
```

> **Tip:** Start with category-level access for flexibility. Narrow down to individual tools when you need to restrict what an agent can do.

---

## 5. Creating New Agents, Personas & Skills

### Creator Agents (Included in Starter Files)

The starter zip from **Step 7** includes three creator agents and their persona files, already in the correct folder structure. Once committed to your repo, they appear automatically in the agent picker:

| File | Location | Purpose |
|------|----------|--------|
| `Agent-Creator.agent.md` | `.github/agents/` | Creates new agent definition files |
| `Persona-Creator.agent.md` | `.github/agents/` | Creates expert persona files |
| `Skill-Creator.agent.md` | `.github/agents/` | Creates reusable skill packages |
| `agent-systems-architect.md` | `.github/agents/personas/` | Persona for Agent-Creator |
| `expertise-modeler.md` | `.github/agents/personas/` | Persona for Persona-Creator |
| `skill-architect.md` | `.github/agents/personas/` | Persona for Skill-Creator |

### Using the Creators

| Creator | What It Builds | How to Invoke |
|---------|---------------|---------------|
| **Agent-Creator** | Complete `.agent.md` files with tools, workflows, constraints | Select agent → describe what you need |
| **Persona-Creator** | Detailed expert personas with methodology and communication style | Select agent → describe the expertise |
| **Skill-Creator** | Skill packages (`SKILL.md` + references) for reusable domain knowledge | Select agent → describe the procedure |

**Example:** Select `Agent-Creator` → *"Create an agent for reviewing Terraform configurations"*

---

## 6. Selecting an Agent & Model

### Open the Chat Panel

The Chat panel is where you interact with agents. Open it by:

- Clicking the **Copilot** icon (sparkle ✨) in the sidebar, or
- Pressing **Ctrl+Alt+I**

Make sure **Agent** mode is selected in the dropdown next to the chat input (see Section 7 for mode details).

### Pick an Agent

- Click the **agent name** in the Chat panel title bar (or press **Ctrl+Shift+P** → `Chat: Select Agent`)
- Choose from repo agents (`.github/agents/`) or local agents
- Each agent has a description — hover to see its specialty

### Pick a Model

- Click the **model name** next to the agent selector
- Or use **Ctrl+Shift+P** → `Chat: Select Model`

| Model | Best For |
|-------|----------|
| **Claude Sonnet** | Default — fast, capable, good for most tasks |
| **Claude Opus** | Complex reasoning, architecture decisions, nuanced analysis |
| **GPT-4o** | Alternative general-purpose, good with Microsoft/Azure topics |
| **Gemini** | Large context window tasks |

> **Tip:** Match the model to the task. Use Sonnet for everyday work, Opus for hard problems.

---

## 7. Agent Modes

### Available Modes

| Mode | Description | When to Use |
|------|-------------|-------------|
| **Ask** | Read-only Q&A — no file edits | Quick questions, explanations |
| **Edit** | Suggests edits you review/accept | Controlled changes, code review |
| **Agent** | Full autonomy — reads, writes, runs commands | Multi-step tasks, building features |

Switch modes with the dropdown next to the chat input.

### Background Agents (Cloud)

Run agents in the background while you keep working:

1. Start an agent task in Chat
2. Click **Continue in Background** (cloud icon) or **Ctrl+Shift+P** → `Chat: Move to Background Agent`
3. The agent runs on GitHub's cloud infrastructure
4. Check status in the **Background Agents** panel or via GitHub notifications

> **Note:** Background agents use the cloud environment — they can't access local tools or terminals.

### Local vs Cloud

| Feature | Local Agent | Background (Cloud) Agent |
|---------|-------------|--------------------------|
| File access | Full workspace | GitHub repo files only |
| Terminal | ✅ Yes | ❌ No |
| MCP servers | ✅ Local MCP | ❌ Not available |
| Speed | Depends on your machine | Runs independently |
| You can keep working | ❌ Blocks chat | ✅ Yes |

---

## 8. Plan Mode

**Plan mode** lets you collaborate on a strategy before any code changes:

1. Type your request in Chat with the agent selected
2. Toggle to **Plan** mode (or prefix with `@plan`)
3. The agent analyzes, outlines a plan, and asks for feedback
4. Iterate on the plan until you're satisfied
5. Switch to **Agent** mode to execute

**When to use Plan mode:**
- Large refactors or multi-file changes
- Architectural decisions
- When you want to review the approach before implementation
- Learning — see how the agent thinks through a problem

---

## 9. Examples to Try

Here are practical prompts you can paste into the Chat panel to see agents and tools in action.

### Web Browsing with Playwright

Requires: `'playwright/*'` tools enabled

| Prompt | What Happens |
|--------|--------------|
| *"Go to https://m365maps.com/matrix.htm and extract the license comparison table for Microsoft 365 E3 vs E5"* | Agent launches a browser, navigates to the page, reads the table, and returns structured data |
| *"Open https://m365maps.com/matrix.htm and tell me which licenses include Microsoft Defender for Endpoint"* | Agent browses the page, searches for the feature, and lists matching license SKUs |
| *"Take a screenshot of https://learn.microsoft.com/en-us/security/ and summarize the main sections"* | Agent navigates, captures a screenshot, and describes what it sees |

> **Agent example:** The **Web Page Review Agent** (`Web Page Review Agent`) combines Playwright + Microsoft Docs MCP to validate web pages for Microsoft product naming accuracy, feature descriptions, and link integrity. Try: *"Switch to the Web Page Review Agent and review https://microsoftpartners.powerappsportals.com/Microsoft-Security-Partners/Protect-Cloud-AI-Platforms-and-Apps/"* — the agent browses the page, checks every Microsoft product name against Microsoft Learn, validates links, and produces a full markdown review report.

### Microsoft Learn Lookups with Microsoft Docs MCP

Requires: `'microsoftdocs/mcp/*'` tools enabled

| Prompt | What Happens |
|--------|--------------|
| *"What is Microsoft Defender XDR and what are its main capabilities?"* | Agent searches Microsoft Learn docs and returns an authoritative summary with source links |
| *"Look up the latest features of Microsoft Entra ID Governance on Microsoft Learn"* | Agent fetches official documentation and summarizes current capabilities |
| *"Find code samples for connecting to Microsoft Graph API using Python"* | Agent searches Microsoft Learn code samples and returns working examples |
| *"Compare Microsoft Sentinel and Microsoft Defender XDR — when should I use each?"* | Agent searches multiple docs pages and synthesizes a comparison |

### Working with Documents (Skills)

Requires: `execute` and `edit` tool categories enabled. These skills are auto-triggered when the agent detects document-related requests.

#### PowerPoint (`.pptx`)

| Prompt | What Happens |
|--------|--------------|
| *"Create a 10-slide presentation on Zero Trust architecture for a partner workshop"* | Agent generates a `.pptx` file with titled slides, bullet points, and speaker notes |
| *"Read the presentation in `#file:workshop-deck.pptx` and summarize each slide"* | Agent extracts text from every slide and returns a structured summary |
| *"Add a new slide about Microsoft Entra to `#file:security-overview.pptx`"* | Agent edits the existing deck and inserts a new slide |

> **Pro tip:** For best results, first ask the agent to draft the presentation flow in Markdown — including slide titles, bullet points, and speaker notes — so you can review and refine the content before generating the `.pptx`. Once the flow looks right, ask the agent to convert it into a PowerPoint. You can also specify color schemes, fonts, and branding (e.g., *"Use a dark blue and white color scheme with Arial font"*) and the skill will apply them to the generated deck.

#### Word Documents (`.docx`)

| Prompt | What Happens |
|--------|--------------|
| *"Create a Word document with a delivery guide for the Cloud Security workshop"* | Agent produces a formatted `.docx` with headings, table of contents, and sections |
| *"Read `#file:proposal.docx` and rewrite the executive summary to be more concise"* | Agent reads the Word file, rewrites the section, and updates the document |
| *"Convert the markdown in `#file:guide.md` to a professional Word document with proper formatting"* | Agent converts Markdown content into a styled `.docx` file |

#### PDF (`.pdf`)

| Prompt | What Happens |
|--------|--------------|
| *"Extract all text and tables from `#file:report.pdf`"* | Agent reads the PDF and returns structured text content |
| *"Merge `#file:part1.pdf` and `#file:part2.pdf` into a single document"* | Agent combines both PDFs into one output file |
| *"Create a PDF summary report from the data in `#file:results.csv`"* | Agent generates a formatted PDF from the tabular data |

#### Excel / Spreadsheets (`.xlsx`)

| Prompt | What Happens |
|--------|--------------|
| *"Create a spreadsheet comparing Microsoft 365 E3 and E5 license features"* | Agent creates a formatted `.xlsx` with comparison columns and feature rows |
| *"Read `#file:data.xlsx` and add a pivot summary sheet"* | Agent reads the workbook, analyzes data, and adds a new summary sheet |
| *"Clean up `#file:export.csv` — fix the headers, remove blank rows, and save as .xlsx"* | Agent processes the messy CSV and produces a clean Excel file |

### Microsoft 365 Data with WorkIQ

Requires: `'workiq/*'` tools enabled

| Prompt | What Happens |
|--------|--------------|
| *"What meetings do I have this week?"* | Agent queries your Microsoft 365 calendar and returns your upcoming schedule |
| *"Find the latest email from my manager about the budget review"* | Agent searches your Outlook inbox and surfaces the relevant email thread |
| *"What files did I work on last week?"* | Agent checks your recent M365 activity and lists recently accessed documents |
| *"Summarize the key action items from my meeting with the Contoso team"* | Agent retrieves meeting details and notes, then extracts action items |

> **Note:** WorkIQ connects to Microsoft 365 Copilot. You'll need to accept the EULA on first use and must have a Microsoft 365 Copilot license.

### Combining Tools

The most powerful prompts combine multiple tools in a single request:

| Prompt | Tools Used |
|--------|-----------|
| *"Look up Microsoft Defender for Cloud features on Microsoft Learn, then create a PowerPoint overview deck"* | Microsoft Docs MCP + pptx skill |
| *"Go to https://m365maps.com/matrix.htm, extract the E5 Security license features, and create an Excel comparison spreadsheet"* | Playwright + xlsx skill |
| *"Search Microsoft Learn for Sentinel pricing tiers, then write a one-page Word summary for partners"* | Microsoft Docs MCP + docx skill |

---

## 10. Quick Tips

| Tip | Details |
|-----|---------|
| **`#file`** | Reference a specific file in your prompt: `#file:README.md` |
| **`#selection`** | Include currently selected code in the prompt |
| **`#terminalLastCommand`** | Include the last terminal command + output |
| **`#problems`** | Include current errors/warnings from the Problems panel |
| **Prompt files** | Create `.prompt.md` files for reusable prompts — share them via the repo |
| **MCP servers** | Add external tools via `settings.json` → `mcp.servers` — agents can call them automatically |
| **Instructions hierarchy** | `copilot-instructions.md` (global) → `.agent.md` (agent) → persona (loaded at runtime) → skills (auto-triggered) |
| **Keyboard shortcuts** | **F1** = Command Palette, **Ctrl+L** = new chat, **Ctrl+I** = inline chat |
| **Agent handoff** | If an agent recommends a specialist agent — switch to that agent for best results |
| **Commit before asking** | In remote repos, commit files before asking agents to work with them — uncommitted files may not be visible |

---

## 11. Troubleshooting

**First rule:** If something doesn't work, copy and paste the error message into the Chat panel and ask the agent to help. Agents can read error messages, diagnose problems, and often fix them automatically.

| Problem | Fix |
|---------|-----|
| **Agent not appearing** in the picker | Verify the file is in `.github/agents/`, the filename ends in `.agent.md`, and the YAML front matter (`---` delimiters, `description`, `tools`) is valid |
| **MCP tools not working** (e.g., Playwright, Docs MCP, WorkIQ) | Check that the MCP server is configured in `settings.json` under `mcp.servers`, or that the required VS Code extension is installed and enabled |
| **Agent can't find or read files** in a remote repo | Commit your files first — uncommitted changes are invisible in the `vscode-vfs://` virtual filesystem |
| **Terminal commands fail** with "file not found" on repo files | Terminals run locally and cannot access `vscode-vfs://` paths. Use the GitHub API or download files first |
| **Skill not auto-triggering** when expected | Check that the skill's `description` field in `SKILL.md` front matter contains keywords that match your prompt topic |
| **Agent ignores instructions** or behaves unexpectedly | Look for conflicts between `copilot-instructions.md` (global) and the `.agent.md` (agent-specific) — agent-level instructions override global ones |
| **Responses getting cut off** or incomplete | Break large tasks into smaller steps. Use **Plan mode** first to outline the approach, then execute in stages |
| **"Tool not available"** errors | Open the agent's `.agent.md` file and verify the tool is listed in the `tools:` array — or use **Configure Tools** (🔧) to enable it |

> **Tip:** When pasting errors, include the full error text — not just the summary. The more context the agent has, the better the diagnosis.

---

*Generated for quick reference. See [VS Code Copilot docs](https://code.visualstudio.com/docs/copilot) for full documentation.*
