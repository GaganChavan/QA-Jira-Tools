# QA Toolkit Added

A collection of AI-powered prompt templates that automate common QA workflows using **Claude Code** or **Gemini CLI**. Each prompt is a self-contained instruction file that turns your AI CLI into an autonomous agent for Jira, Confluence, and Xray operations.

---

## What's Included

| Prompt | What it does | Input | Output |
|--------|-------------|-------|--------|
| **Jira Bug Ticket Creator** | Analyzes a screenshot/video of a bug and creates a fully populated Jira bug ticket | Bug screenshot or video | Jira ticket URL |
| **Release Note Creator** | Creates a Confluence release notes page, PSE deployment ticket, and Test Execution ticket | Build version number | Confluence page + PSE ticket + Test Execution ticket |
| **Dashboard Creator** | Creates a Jira saved filter and dashboard with 4 pie chart gadgets | Version name | Dashboard URL |
| **Xray Test Set Exporter** | Exports all test cases from an Xray Test Set to CSV with full step details | Test Set key | CSV file |
| **Test Case Generator** | Generates test cases from feature documentation (Confluence, OpenAPI, PRDs) | Feature docs | CSV file |

---

## Prerequisites

### 1. AI CLI Tool (Required)

Install one of the following:

- **Claude Code**: https://docs.anthropic.com/en/docs/claude-code
- **Gemini CLI**: https://github.com/google-gemini/gemini-cli

### 2. Atlassian MCP Server (Required for most prompts)

The Atlassian MCP server provides OAuth-based access to Jira and Confluence. Required for: Jira Ticket Creator, Release Note Creator, Xray Test Set Exporter.

**Setup for Claude Code:**
Follow the Atlassian MCP setup guide and connect it to your Claude Code instance. The MCP server handles authentication via OAuth — no API token needed for basic Jira/Confluence operations.

### 3. Jira API Token (Required for some prompts)

Needed for: **Dashboard Creator** (always), **Jira Ticket Creator** (only for file attachments), **Release Note Creator** (fallback operations).

1. Generate a token at: https://id.atlassian.com/manage-profile/security/api-tokens
2. The token is saved automatically during first-time setup to `Config/jira_credentials.json`
3. If you want to set it up manually:
   ```json
   // Config/jira_credentials.json
   {
     "email": "your.email@company.com",
     "api_token": "your-api-token"
   }
   ```

### 4. Playwright MCP Server (Required for Xray operations)

Needed for: **Release Note Creator** (Test Execution via Xray), **Xray Test Set Exporter** (test step extraction).

Xray stores test steps in a browser iframe that cannot be accessed via REST API or MCP. Playwright automates the browser to extract this data.

**Important:** Playwright opens a fresh browser with no session. You will be prompted to log in to Jira the first time in each session.

### 5. ffmpeg (Required for video processing only)

Needed only when using the **Jira Ticket Creator** with video recordings.

- **Windows**: `winget install ffmpeg` or place `ffmpeg.exe` in the `tools/` folder
- **Mac**: `brew install ffmpeg`
- **Linux**: `sudo apt install ffmpeg`

The path is auto-detected on first use and cached in `Config/ffmpeg_path.txt`.

---

## Getting Started

### Step 1: Clone the repo

```bash
git clone <repo-url>
cd "QA Toolkit"
```

### Step 2: Open in your AI CLI

```bash
# Claude Code
claude

# Gemini CLI
gemini
```

### Step 3: Run a prompt

Pass the prompt file along with your input. The syntax depends on your CLI:

**Claude Code:**
```
& 'Prompts/Jira ticket creator.md' <attach screenshot>
& 'Prompts/Release note creator.md' CARES v.1.0.96.151
& 'Prompts/Dashboard creator.md' CARES v.1.0.96.151
& 'Prompts/Xray test set exporter.md' CARES-8725
& 'Prompts/Test case new.md' <provide feature docs>
```

### Step 4: First-time setup (automatic)

On first run of each prompt, you'll be guided through a one-time setup:

- **Jira Ticket Creator**: Asks for project key, assignee, labels, and optional people fields. Auto-discovers all Jira custom field IDs.
- **Release Note Creator**: Asks for Confluence parent page ID and sign-off people. Cached per-project.
- **Dashboard Creator**: Requires `Config/jira_credentials.json` (see Prerequisites).

All configuration is saved to the `Config/` folder and reused automatically on future runs.

---

## How Each Prompt Works

### Jira Bug Ticket Creator

1. You provide a screenshot, image, or video of a bug
2. The AI analyzes the attachment to extract: bug summary, steps to reproduce, actual result, expected result
3. It auto-determines Priority, Impact, Environment, and CNC Label from the bug content
4. Creates a fully populated Jira bug ticket with all custom fields
5. Optionally attaches the file to the ticket (requires API token)
6. For videos: compresses if >20MB, extracts frames via scene detection, analyzes frames

### Release Note Creator

1. You provide a build version number (e.g., `CARES v.1.0.96.151`)
2. Auto-fetches: release version details, tickets in the build, Test Set, Dashboard
3. Creates a Test Execution ticket and marks all tests as PASSED (via Xray browser automation)
4. Creates a PSE deployment ticket with smart links and status lozenges
5. Builds a Confluence release notes page with a structured table
6. Links everything together (PSE ticket references Confluence page, etc.)
7. Detects hotfix builds (5+ version segments) and adjusts the workflow accordingly

### Dashboard Creator

1. You provide a version name (e.g., `CARES v.1.0.96.151`)
2. Creates a saved Jira filter with JQL covering both fixVersion and affectedVersion
3. Creates a dashboard with 4 pie chart gadgets: Assignee, Issue Type, Status, Priority
4. All API calls are batched into a single command for efficiency

### Xray Test Set Exporter

1. You provide a Test Set key (e.g., `CARES-8725`)
2. Finds all linked Test issues using multiple JQL strategies
3. For each test: fetches Jira fields + opens the browser to extract Xray test steps from the iframe
4. Exports everything to a CSV file with 15+ columns

### Test Case Generator

1. You provide feature documentation (Confluence URL, OpenAPI spec, or text description)
2. Generates 15-25 test cases covering positive, negative, and edge case scenarios
3. Outputs a CSV file with: Test Case Title, Steps, Expected Result, Test Data, Labels
4. No API calls needed — pure AI generation

---

## Project Structure

```
QA Toolkit/
├── Prompts/                        # All prompt template files
│   ├── Jira ticket creator.md      # Bug ticket creation from screenshots/videos
│   ├── Release note creator.md     # Confluence release notes + PSE + Test Execution
│   ├── Dashboard creator.md        # Jira filter + dashboard with pie charts
│   ├── Xray test set exporter.md   # Export Xray test cases to CSV
│   ├── Test case new.md            # Generate test cases from feature docs
│   └── README.md                   # Quick reference for all prompts
├── Config/                         # Auto-generated configs (gitignored, per-machine)
│   ├── jira_config_{PROJECT}.json  # Per-project Jira field mappings
│   ├── jira_credentials.json       # API token (shared across projects)
│   ├── default_project.txt         # Current default project key
│   ├── confluence_parent_{PROJ}.txt# Confluence parent page ID per project
│   ├── signoff_people_{PROJ}.json  # Release note sign-off people per project
│   └── ffmpeg_path.txt             # Cached ffmpeg executable path
├── Test Case/                      # Output folder for generated CSV files
├── Attachments/                    # User-provided screenshots and videos
├── tools/                          # ffmpeg binaries (optional, for video processing)
├── CLAUDE.md                       # Project instructions for Claude Code
├── GEMINI.md                       # Project instructions for Gemini CLI
└── .gitignore                      # Excludes Config/, videos, node_modules
```

---

## Configuration Files

All config files are **gitignored** and auto-generated per machine. When you clone the repo, the `Config/` folder will be empty — each prompt handles its own first-time setup.

| File | Created by | Purpose |
|------|-----------|---------|
| `jira_config_{PROJECT}.json` | Jira Ticket Creator | Project-specific field IDs, assignee, labels, CNC labels |
| `jira_credentials.json` | Any prompt needing API token | Email + API token for Jira REST API calls |
| `default_project.txt` | Jira Ticket Creator | Tracks which project is the current default |
| `confluence_parent_{PROJ}.txt` | Release Note Creator | Confluence parent page ID for each project |
| `signoff_people_{PROJ}.json` | Release Note Creator | Sign-off people names and account IDs |
| `ffmpeg_path.txt` | Jira Ticket Creator (video) | Cached path to ffmpeg executable |

---

## Multi-Project Support

The toolkit supports multiple Jira projects. Each project gets its own config file with project-specific settings (field IDs, assignees, labels, etc.).

- **Switch projects**: Tell the AI "switch to CARES" or "use NAV"
- **List projects**: "list projects" or "show configs"
- **Reconfigure**: "reconfigure CARES" to re-run setup for a specific project

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| MCP tools not available | Ensure the Atlassian MCP server is connected in your CLI settings |
| Jira API returns 401 | Regenerate your API token at https://id.atlassian.com/manage-profile/security/api-tokens and update `Config/jira_credentials.json` |
| Xray iframe empty | Wait longer (15s instead of 10s). Ensure you're logged in to Jira in the Playwright browser |
| ffmpeg not found | Install via `winget install ffmpeg` (Windows), `brew install ffmpeg` (Mac), or provide the full path when prompted |
| Dashboard/filter creation fails | Ensure `Config/jira_credentials.json` exists — MCP cannot create filters or dashboards |
| Confluence page creation fails | Verify the parent page ID in `Config/confluence_parent_{PROJ}.txt` is correct |
| Wrong project used | Check `Config/default_project.txt` or explicitly specify the project in your command |
