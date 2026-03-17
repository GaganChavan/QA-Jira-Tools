# QA Toolkit - Gemini CLI Project Configuration

## Project Purpose
QA automation toolkit with multiple prompts for Jira ticket creation, release notes, dashboards, and test management.

## IMPORTANT: How This Project Works
Each task has a **detailed prompt file** in the `Prompts/` directory. When the user asks to perform a task, **you MUST read the corresponding prompt file first** and follow its instructions exactly. The prompt files contain all the logic, field mappings, API calls, and decision trees.

## Prompt Files (READ THE CORRECT ONE BEFORE ANY TASK)
| User asks to... | Read this file |
|---|---|
| Create a bug ticket | `Prompts/Jira ticket creator.md` |
| Create a release note | `Prompts/Release note creator.md` |
| Create a dashboard or filter | `Prompts/Dashboard creator.md` |
| Export test cases from Xray | `Prompts/Xray test set exporter.md` |
| Generate test cases | `Prompts/Test case generator.md` |

## Config Directory (CRITICAL for Fresh Clones)
- All config files are in `Config/` and are **gitignored** (machine-specific, not committed)
- On a fresh clone, `Config/` will NOT exist — create it with `mkdir -p Config` before checking for any config file
- If a config file exists, **load it silently and do NOT re-ask the user for setup details**
- Only run first-time setup when the config file does NOT exist

## ffmpeg Setup (CRITICAL - READ FIRST FOR VIDEO TASKS)
- ffmpeg path is resolved dynamically per user — see `Prompts/Jira ticket creator.md` PRE-CHECK section
- The resolved path is cached in `Config/ffmpeg_path.txt` (gitignored, per-machine)
- Resolution order: saved path → system PATH → ask user
- Once resolved, all subsequent video tasks reuse the saved path automatically (no repeated prompts)
- **DO NOT hardcode any machine-specific ffmpeg path in this file or the template**

## Jira Configuration
- All project configs are stored in `Config/jira_config_{PROJECT_KEY}.json` (per project, gitignored)
- Default project is tracked in `Config/default_project.txt` (gitignored)
- API credentials (optional, for file attachments) in `Config/jira_credentials.json` (gitignored)
- First-time setup is handled automatically by the template when no config exists

## Video Processing Workflow
1. Check video size. If >20MB, compress with ffmpeg (CRF 28, then 32, then 35)
2. Extract frames using scene-change detection: `fps=1,select='gt(scene,0.3)'`
3. If <3 frames, re-extract with fixed interval: `fps=0.5`
4. Save frames to: `Video Frame Capture/<video_name>/frame_XXX.png`
5. Analyze frames to extract bug details
6. Create Jira ticket with all fields populated
7. Cleanup temporary files (compressed video, extracted frames)

## Important Rules
- NEVER use `#` symbol in any ADF field values
- Steps must be separate ADF paragraphs (not orderedList)
- Always do a separate PUT call for assignee after ticket creation
- `customfield_10034` (Environment to Verify) requires ADF format, not plain string
- Attach files to tickets ONLY if `Config/jira_credentials.json` exists (API token configured)

## Release Note Creator
- Prompt file: `Prompts/Release note creator.md`
- Read this file when the user asks to create a release note
- **Only input required**: Build version number (e.g., "CARES v.1.0.96.151")
- Everything else is auto-fetched from Jira/Confluence or loaded from prompt defaults
- Uses **Atlassian MCP server** for all Jira/Confluence operations (OAuth-based, no API token needed)
- Parent page ID is asked from user on first run per project, then cached in `Config/confluence_parent_{PROJECT_KEY}.txt`
- Major tasks are derived from the release version's `description` field first; falls back to individual ticket summaries
- Dashboards are fetched per-release by searching the Jira dashboards API — never hardcoded
- Browser automation (Playwright or equivalent) is still required for Xray Test Execution (iframe-based, no REST/MCP API)

## Dashboard Creator
- Prompt file: `Prompts/Dashboard creator.md`
- Read this file when the user asks to create a dashboard or filter
- **Only input required**: Version name (e.g., "CARES v.1.0.96.151")
- Creates a single saved Jira filter (JQL: fixVersion OR affectedVersion) and a dashboard with 4 pie chart gadgets (Assignee, Issue Type, Status, Priority)
- Uses **Jira REST API** (requires `Config/jira_credentials.json`) — MCP does not support filter/dashboard creation
- Works for any project using the same multi-project config pattern
