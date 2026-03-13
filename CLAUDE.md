# Jira Bug Ticket Creator - Project Configuration

## Project Purpose
Autonomous Jira bug ticket creator. When the user provides a screenshot, image, or video of a bug along with the prompt file, analyze the attachment and create a Jira ticket immediately.

## ffmpeg Setup (CRITICAL - READ FIRST FOR VIDEO TASKS)
- ffmpeg path is resolved dynamically per user — see `Prompts/Jira ticket creator.md` PRE-CHECK section
- The resolved path is cached in `Config/ffmpeg_path.txt` (gitignored, per-machine)
- Resolution order: saved path → system PATH → ask user
- Once resolved, all subsequent video tasks reuse the saved path automatically (no repeated prompts)
- **DO NOT hardcode any machine-specific ffmpeg path in this file or the template**

## Prompt File
- The main instruction file is at: `Prompts\Jira ticket creator.md`
- Read this file when the user asks to create a bug ticket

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
- Parent page ID is asked from user on first run per project, then cached in `Config/confluence_parent_{PROJECT_KEY}.txt` (gitignored)
- Major tasks are derived from the release version's `description` field first; falls back to individual ticket summaries
- Dashboards are fetched per-release by searching the Jira dashboards API — never hardcoded
- Playwright is still required for Xray Test Execution (iframe-based, no MCP/API access)

## Dashboard Creator
- Prompt file: `Prompts/Dashboard creator.md`
- Read this file when the user asks to create a dashboard or filter
- **Only input required**: Version name (e.g., "CARES v.1.0.96.151")
- Creates a single saved Jira filter (JQL: fixVersion OR affectedVersion) and a dashboard with 4 pie chart gadgets (Assignee, Issue Type, Status, Priority)
- Uses **Jira REST API** (requires `Config/jira_credentials.json`) — MCP does not support filter/dashboard creation
- Works for any project using the same multi-project config pattern
