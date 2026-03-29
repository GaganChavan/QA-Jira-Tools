# Release Note Creator - Confluence Page Template

## PURPOSE
Create a release note page in Confluence following the exact template structure. This prompt requires **only the build version number** from the user — everything else is auto-fetched from Jira/Confluence or loaded from defaults. Only ask the user when auto-fetch fails.

## TOOL STRATEGY
This prompt is designed to work across multiple AI CLI tools (Claude Code, Cursor, Gemini CLI, etc.):
- **Primary**: **Atlassian MCP server** (OAuth-based, no API token needed) for most Jira/Confluence operations
- **Fallback**: **Jira REST API via curl** using credentials from `Config/jira_credentials.json` — used when MCP cannot handle a specific operation (e.g., raw ADF updates, version description lookup, dashboard search)
- **For Xray Test Execution** → always use browser automation (Playwright or equivalent), as Xray has no MCP/REST API
- **For PSE description** (requires ADF with inlineCards/mentions) → use browser REST API or Jira API token (MCP cannot pass raw ADF)
- The Atlassian MCP server must be connected before running this prompt

### Jira API Credentials (Optional Fallback)
- File: `Config/jira_credentials.json`
- Format: `{"email": "user@domain.com", "api_token": "your-token"}`
- Base64 encode `email:api_token` for the `Authorization: Basic` header
- Used only when MCP tools cannot perform the required operation
- If credentials file doesn't exist and MCP fails → ask the user

---

## STEP 0: ENSURE CONFIG DIRECTORY EXISTS

Before reading any config files, verify the `Config/` directory exists:
```bash
mkdir -p "{WORKING_DIRECTORY}/Config"
```
> On a fresh clone of this repository, the `Config/` directory will NOT exist because all config files are gitignored.
> If the directory was just created (i.e., it didn't exist before), all config lookups below will naturally fall through to "ask the user" paths.

---

## STEP 1: PARSE BUILD VERSION AND GATHER USER INPUT

The user provides a single input: the build version string. Additionally, ask the user for the **target deployment URL** (e.g., `https://www.lsep.in/`, `https://qa.core.local-ei.study`).

### Accepted Formats:
- `CARES v.1.0.96.151` (project key + version)
- `v.1.0.96.151` (version only — project key from default)
- `1.0.96.151` (bare version — auto-prefixed with `v.`)

### Parsing Logic:
1. **Project Key**: Extract the first word if it matches a known project (CARES, MIRA, NAV, etc.)
   - If no project key in input → read from `Config/default_project.txt`
   - If that file doesn't exist → ask the user for the project key
2. **Build Number**: The version string portion (e.g., `v.1.0.96.151`)
   - If input doesn't start with `v.`, prepend `v.` automatically
3. **Hotfix Detection**: Count the number of dot-separated segments in the version number (after `v.`).
   - **Regular build**: 4 segments (e.g., `v.1.0.96.151`) → normal flow
   - **Hotfix build**: 5+ segments (e.g., `v.1.0.97.151.02`) → set `IS_HOTFIX = true`
   - When `IS_HOTFIX = true`:
     - Dashboard is automatically **N/A** (skip dashboard search entirely)
     - **Ask the user** whether a Test Set is available (instead of auto-searching). If user says no → mark Test Set and Test Execution as N/A
     - PSE ticket summary uses prefix: `[Hotfix] Deployment ticket for {PROJECT_KEY} {BUILD_NUMBER}`
4. **Release Date**: Always use TODAY's date. Format: `DD MMM YYYY` (e.g., `07 MAR 2026`). Never ask the user.
5. **Target URL**: Ask the user for the target deployment URL (the production/staging URL where this build will be deployed). This is used in the PSE ticket description table.
6. **Parent Page**:
   - Check if `Config/confluence_parent_{PROJECT_KEY}.txt` exists
   - If YES → use the saved parent page ID from that file. **Do NOT ask the user again.**
   - If NO (first time for this project) → ask user for the Confluence parent page URL or ID, extract the page ID, and save it to `Config/confluence_parent_{PROJECT_KEY}.txt` for future use
7. **Sign-off People** (for Confluence Row 11 + PSE QA Lead):
   - Check if `Config/signoff_people_{PROJECT_KEY}.json` exists
   - If YES → load the saved sign-off people from that file. **Do NOT ask the user again.**
   - If NO (first time for this project) → ask user: "Who are the sign-off people for release notes? (e.g., Kalpana V K, Venkata SurendraKumar Yeluri)"
     - Look up each name using MCP account lookup to get their account IDs
     - Save to `Config/signoff_people_{PROJECT_KEY}.json` in format: `[{"name": "Display Name", "accountId": "id"}, ...]`
   - The **first person** in this list is automatically used as the **QA Lead** on the PSE ticket (`customfield_10065`)

> **CRITICAL: Config files are one-time setup only.** Once `confluence_parent_{PROJECT_KEY}.txt` or
> `signoff_people_{PROJECT_KEY}.json` exists, NEVER re-ask the user for these values. Just load and use them silently.
> Only re-ask if the user explicitly says "reconfigure" or "reset".

---

## STEP 2: AUTO-FETCH EVERYTHING FROM JIRA

### 2a. Find Release Version
Search for the release version matching the build number:
- **IMPORTANT**: The version name in Jira often includes the project key prefix (e.g., `CARES v.1.0.96.151`, not just `v.1.0.96.151`)

**Method 1 — MCP (Primary):**
- Try JQL search with full name first: `project = {PROJECT_KEY} AND fixVersion = "{PROJECT_KEY} {BUILD_NUMBER}" ORDER BY created DESC` with fields `["summary","fixVersions"]`
- If no results, retry with just the build number: `fixVersion = "{BUILD_NUMBER}"`
- From the first result's `fixVersions` array, extract the matching version's **id** (VERSION_ID) and **name** (VERSION_NAME)
- If no issues found, try Rovo search for the version name

**Method 2 — Jira REST API Fallback (if MCP fails):**
- If `Config/jira_credentials.json` exists, call the versions API directly:
  ```
  curl "https://ei-study.atlassian.net/rest/api/3/project/{PROJECT_KEY}/version?query={BUILD_NUMBER}&status=released,unreleased" \
    -H "Authorization: Basic {BASE64_ENCODED_CREDENTIALS}"
  ```
- From the response `values` array, find the version matching the build number → extract `id` (VERSION_ID) and `name` (VERSION_NAME)

- Build release URL: `https://ei-study.atlassian.net/projects/{PROJECT_KEY}/versions/{VERSION_ID}/tab/release-report-all-issues`

### 2b. Major Tasks + QA Tested Areas
Derive major tasks and QA tested areas from the **tickets attached to the build version** (fixVersion):

**Step 1 — Search for Epic, Task, Story tickets first:**
- JQL: `project = {PROJECT_KEY} AND fixVersion = "{VERSION_NAME}" AND issuetype in (Epic, Story, Task) ORDER BY rank ASC`
- Use each issue's `summary` field as a major task item

**Step 2 — Fallback to Bug tickets (only if Step 1 returns no results):**
- JQL: `project = {PROJECT_KEY} AND fixVersion = "{VERSION_NAME}" AND issuetype = Bug ORDER BY rank ASC`
- Use each bug's `summary` field as a major task item

- For QA tested areas, group the tasks by component or area if available, otherwise use the same list

### 2c. Find Test Set
**If `IS_HOTFIX = true`**: Ask the user: "Is a Test Set available for this hotfix build? If yes, provide the Test Set ticket key." If user says no → set Test Set = N/A and skip Test Execution (Step 3).

**If regular build**: Search for a matching Test Set:
- JQL: `project = {PROJECT_KEY} AND issuetype = "Test Set" AND summary ~ "{BUILD_NUMBER}"`
- If found → use its key (e.g., CARES-8725)
- If NOT found → ask the user for the Test Set ticket key

### 2d. Find Dashboard
**If `IS_HOTFIX = true`**: Skip dashboard search entirely. Set Dashboard = N/A.

**If regular build**: Search for a Jira dashboard matching this release:
- **NOTE**: Rovo search does NOT index Jira dashboards — do not rely on it alone
- Each release has its own dashboard — this MUST be fetched per-release, NEVER hardcoded

**Strategy (in priority order):**

1. **Jira REST API (Preferred)**: If `Config/jira_credentials.json` exists, search dashboards directly:
   ```
   curl "https://ei-study.atlassian.net/rest/api/3/dashboard/search?dashboardName={PROJECT_KEY}+{BUILD_NUMBER}" \
     -H "Authorization: Basic {BASE64_ENCODED_CREDENTIALS}"
   ```
   From the response `values` array, extract the matching dashboard's `id` (DASHBOARD_ID)

2. **Rovo Search**: Search for `"{PROJECT_KEY} {BUILD_NUMBER} dashboard"` — may find references in Confluence pages or Jira issues that contain the dashboard link

3. **Ask User**: If none of the above methods find a match → ask the user for the dashboard URL or ID

- Build URL: `https://ei-study.atlassian.net/jira/dashboards/{DASHBOARD_ID}`

### 2e. All Other Fields — Use Defaults
These fields use fixed defaults from the REFERENCE DATA section below:
- **Sign-off Type**: "QA sign off"
- **Types of Testing**: "End to End Testing"
- **Online/Offline Mode**: "Online"
- **Known Issues**: "-"
- **UAT Sign-off**: "N/A" (default)
- **Production deployment date**: (empty - to be filled later by PSE team)
- **Sign-off People**: Use defaults from REFERENCE DATA
- **Parent Page**: From `Config/confluence_parent_{PROJECT_KEY}.txt`

---

## STEP 2b: VALIDATION & USER CONFIRMATION

Before proceeding, show the user a summary of all auto-fetched data:

```
BUILD VERSION:    {PROJECT_KEY} {BUILD_NUMBER}
BUILD TYPE:       {Regular / Hotfix}
RELEASE DATE:     {RELEASE_DATE}
RELEASE VERSION:  {VERSION_NAME} (ID: {VERSION_ID})
TARGET URL:       {TARGET_URL}
MAJOR TASKS:      {list of tasks} [Source: version description / ticket summaries]
QA TESTED AREAS:  {list of areas}
TEST SET:         {TEST_SET_KEY or N/A}
DASHBOARD:        {DASHBOARD_URL or N/A}
SIGN-OFF TYPE:    QA sign off
TESTING TYPES:    End to End Testing
ONLINE/OFFLINE:   Online
UAT SIGN-OFF:     N/A
PROD DEPLOY DATE: (empty)
KNOWN ISSUES:     -
QA LEAD:          {first person from SIGN-OFF PEOPLE list}
SIGN-OFF PEOPLE:  {loaded from Config/signoff_people_{PROJECT_KEY}.json or asked from user}
PARENT PAGE:      {PARENT_PAGE_ID}
PSE SUMMARY:      {[Hotfix] if hotfix} Deployment ticket for {PROJECT_KEY} {BUILD_NUMBER}
```

Ask: "Does this look correct? Should I proceed or do you want to change anything?"

Only proceed after user confirms.

---

## STEP 3: CREATE TEST EXECUTION

Create a Test Execution ticket and populate it with test cases from the matching Test Set.

### 3a. Create Test Execution Ticket
Create a Jira issue using the MCP create issue tool:

Fields:
- **Project**: Same as the release project (e.g., CARES)
- **Issue Type**: Test Execution (ID: 10020)
- **Summary**: `{PROJECT_KEY} {BUILD_NUMBER} - Test Execution` (e.g., `CARES v.1.0.96.151 - Test Execution`)
- **Fix Version**: Set to the release version

### 3b. Add Tests from Test Set via Browser Automation
Xray Cloud has no REST/MCP API for this — use browser automation (Playwright, Puppeteer, or equivalent):

1. **CRITICAL**: The browser opens with NO cookies/session. ALWAYS navigate to the Jira login page first and let the user log in before proceeding.
2. **Navigate** to the Test Execution ticket: `https://ei-study.atlassian.net/browse/{TEST_EXEC_KEY}`
3. **Wait** for the Xray iframe to load (wait ~10 seconds)
4. **Click** "Add Tests" button inside the Xray iframe
5. **Select** "Tests from test sets" from the dropdown menu
6. **Type** the Test Set key (e.g., CARES-8725) in the search textbox
7. **Select** the matching result from the dropdown
8. **Click** "Add Selected" button to add all tests

### 3c. Mark All Tests as PASSED
Your goal is **PASSED: N (100%)** for the Test Execution (every test run must be executed and marked passed).

**Preferred (bulk) flow (fastest):**
1. **Click** "More" bulk selection button -> Select "All" to select all tests
2. **Click** "(N) Selected More" button -> "Execute"
3. If an "Execute status" / status picker appears, **choose** "PASSED" and **confirm/save**
4. **Verify** the Overall Execution Status shows "PASSED: N (100%)"

**Fallback (per-test) flow (always works, slower):**
1. In the Tests table, iterate all rows (across pages) and for each test:
   - Click the row's **Execute** button/link (opens Xray Testing Board for that test run)
   - Set the execution status to **PASSED**
   - Save/Submit
   - Navigate back to the Test Execution issue
2. Continue until no tests remain in TO DO.
3. **Verify** the Overall Execution Status shows "PASSED: N (100%)"

**Hard requirement:** do not stop at "PASSED: 1" or partial completion. Keep executing until 100%.

### 3d. Important Notes:
- The Xray iframe has frame-scoped element refs (e.g., `f1e*` in Playwright)
- Always wait for the iframe to load before interacting
- If there are multiple pages of tests, select "All" (not just "Current Page")

Store the created Test Execution ticket key for use in the Confluence page (Row 3 QA Sign-off field).

---

## STEP 4: CREATE PSE DEPLOYMENT TICKET

Create a Jira ticket in the **PSE** project for deployment using the MCP create issue tool.

Fields:
- **Project**: PSE
- **Issue Type**: Task
- **Summary**:
  - If `IS_HOTFIX = true`: `[Hotfix] Deployment ticket for {PROJECT_KEY} {BUILD_NUMBER}`
  - If regular build: `Deployment ticket for {PROJECT_KEY} {BUILD_NUMBER}`
- **Assignee**: Darshik Marvaniya (Account ID: `712020:92013021-5078-47cd-ac4d-cd365f07ca7d`)
- **Labels**: `["Deployment", "PSE-Cloud-Infra", "aws"]`
- **Description**: Use the detailed ADF format below (matching PSE-17088 template)

### PSE Description ADF Structure:
The description follows the PSE-17088 reference format with a heading, a build details table, and an ordered checklist.

```
Heading (level 2): "Deploy following build to the production."

Table (2 columns, 3 rows, layout: "center", width: 1010):
  Column widths: [90, 616]
  Row 1:  "Build"  | inlineCard to release URL (e.g., https://ei-study.atlassian.net/projects/{PROJECT_KEY}/versions/{VERSION_ID}/tab/release-report-all-issues)
  Row 2:  "Target" | {TARGET_URL} as a hyperlink (with "link" and "underline" marks), or plain text if not a URL
  Row 3:  "PFA"    | "{PROJECT_KEY}_{BUILD_NUMBER}.zip" as heading level 1

OrderedList:
  1. "Confirm the fix version of the respective sprint"
  2. "QA Sign-off - status:" + status node { text: "DONE", color: "green" }
  3. "UAT Sign-off - N/A"
  4. "PSE Sign-off - N/A"
  5. "Deployment guide:"
     Nested OrderedList:
       a. "application specific configuration (including production environment mode configs, cron set up, etc.) - N/A"
       b. "production topology specific configuration - e.g., in production we may have more nodes for Elastic Search, etc - N/A"
       c. "pre-deployment checks - backup, connection draining, data base backup, etc - N/A"
       d. "during deployment activities - site under maintenance, etc"
          Nested OrderedList:
            i.   "release notes of the new version - " [inlineCard to Confluence release note page]
            ii.  "new monitoring needs - N/A"
            iii. "new alert notification needs - N/A"
            iv.  "infrastructure upgrade requests as part of this new feature - N/A"
            v.   "expected load of this new version - N/A"
            vi.  "Bitbucket node from where the pull has to be taken - this has to be automated eventually sequence of deploying each system, component, script (scripts must be idempotent)"
       e. "post-deployment checks - smoke testing in production, removal of deployment packages, managing caching, etc"
       f. "roll back instructions"
  6. "Deployment Sign-off by PSE team"
  7. "Sanity check sign off by"
```

### QA Sign-off Status Lozenge (ADF Node):
The QA Sign-off line (item 2) must use a Jira `status` ADF node to render a green "DONE" lozenge:
```json
{
  "type": "status",
  "attrs": {
    "text": "DONE",
    "color": "green",
    "localId": "<uuid>",
    "style": ""
  }
}
```
This renders as a green badge in the Jira description (matching PSE-17088).

### Build Details Table (ADF Node):
The table uses 2 columns (colwidths: [90, 616]) with white background on all cells:
- **Row 1 (Build)**: Second cell contains an `inlineCard` node pointing to the release version URL
- **Row 2 (Target)**: Second cell contains the target URL as text with `link` mark (href) and `underline` mark
- **Row 3 (PFA)**: Second cell contains the build zip filename as a `heading` level 1

### Important Notes for PSE Description:
- The release notes link (item d.i) should be an `inlineCard` pointing to the Confluence page created in Step 7
- Since the Confluence page is created AFTER the PSE ticket, the description must be updated with the release notes link after page creation
- The QA Sign-off status lozenge uses ADF `status` node type (not plain text) — this renders the green "DONE" badge
- The Build table uses `inlineCard` for the release version link (renders as a smart card)
- The Target URL uses `link` + `underline` marks on plain text
- **MCP limitation**: The MCP `editJiraIssue` tool expects the `description` field as **markdown** (not raw ADF JSON). It converts markdown to ADF internally. This means status lozenges, inlineCards, and link marks will NOT render correctly via MCP. **Do NOT use MCP for the PSE description.**

### PSE Description Update Strategy (Priority Order):
1. **Browser REST API (Preferred)**: Since the browser is already open for Xray automation (Step 3), use `browser_evaluate` or equivalent to execute a `fetch()` call to `PUT /rest/api/3/issue/{PSE_KEY}` with the full ADF JSON body containing `inlineCard`, `status`, and `link` mark nodes. This produces proper smart links, status lozenges, and hyperlinks.
2. **Jira API Token Fallback**: If browser automation is not available, check if `Config/jira_credentials.json` exists. If it does, use the Jira REST API directly via curl:
   ```
   curl -X PUT "https://ei-study.atlassian.net/rest/api/3/issue/{PSE_KEY}" \
     -H "Authorization: Basic {BASE64_ENCODED_CREDENTIALS}" \
     -H "Content-Type: application/json" \
     -d '{"fields": {"description": {ADF_JSON_OBJECT}}}'
   ```
   The credentials file format: `{"email": "user@domain.com", "api_token": "your-token"}`
   Base64 encode: `email:api_token`
3. **MCP Markdown Fallback (Last Resort)**: If neither browser nor API token is available, use MCP `editJiraIssue` with markdown. Status lozenges and smart links will NOT render correctly — note this in the final report.

Store the created PSE ticket key (e.g., PSE-17202) for use in the Confluence page.

### Set QA Lead Custom Field:
After creating the PSE ticket, set the QA Lead custom field using MCP:
- **Field**: `customfield_10065` (QA Lead)
- **Value**: The **first person** from the sign-off people list (loaded from `Config/signoff_people_{PROJECT_KEY}.json`)
- Use `editJiraIssue` with `fields: {"customfield_10065": {"accountId": "{FIRST_SIGNOFF_PERSON_ACCOUNT_ID}"}}`

### Add QA Sign-off Comment:
After creating the PSE ticket, immediately add a comment "QA Sign off done" (plain text, no bold) using the MCP add comment tool.

---

## STEP 5: RESOLVE SIGN-OFF PEOPLE

Use the sign-off people loaded from `Config/signoff_people_{PROJECT_KEY}.json` (resolved in Step 1, item 7).
- Each entry has `name` and `accountId` — use these for `mention` nodes in Row 11 of the Confluence table.
- If the user specified different people during the validation step, update the config file with the new list.

---

## STEP 6: BUILD THE ADF CONTENT

Create the page body in **Atlassian Document Format (ADF)** with this exact structure:

### Page Title Format:
`{PROJECT_KEY} {BUILD_NUMBER}({RELEASE_DATE})`

Example: `CARES v.1.0.98.146.01 (03 March 2026)`

### ADF Body Structure:

```
Paragraph: "Hi All,"

Paragraph: "We have done the Build {PROJECT_KEY} {BUILD_NUMBER} release with **{SIGN_OFF_TYPE}**, here are the details of the changes that went to production."
  hardBreak
  **"Major Task:-"**

OrderedList:
  - ListItem: {major_task_1}
  - ListItem: {major_task_2}
  - ... (one per major task)

Table (3 columns: S# | Items | Comments):
  Header Row (background: #fce6a4, center-aligned, bold):
    S# | Items | Comments

  Row 1:  1 | Jira Release Link (contains all the Jira as part of this build) | inlineCard to release URL
  Row 2:  2 | GIT (code) node link tagged to this release | "Branch: release/Release"
  Row 3:  3 | QA Sign-off: Test Execution Jira, and PDF document | inlineCard to Test Execution ticket created in Step 3
  Row 4:  4 | QA: Tested impacted areas | orderedList of tested areas
  Row 5:  5 | QA: Types of testing | "{types_of_testing}"
  Row 6:  6 | QA: Online/Offline mode | "{online_offline}"
  Row 7:  7 | UAT Sign-off: Test Execution Jira, and PDF document | "N/A"
  Row 8:  8 | Field pilot sign-off (for critical builds) | "Not Applicable"
  Row 9:  9 | Production deployment date | (empty - to be filled later)
  Row 10: 10 | Production deployment Jira | inlineCard to PSE ticket
  Row 11: 11 | Release notes (Signed off by Product analyst, Tech Lead/Manager, QA Director) | @mentions
  Row 12: 12 | Known/Open issues | "{known_issues}"
  Row 13: 13 | Dashboard link | inlineCard to dashboard URL
```

### Table Cell Specifications:
- **Column widths**: S# = 68, Items = 431, Comments = 461
- **Header row background**: `#fce6a4` (yellow)
- **Data rows background**: `#ffffff` (white)
- **S# column**: center-aligned
- **Row 1 Comments cell**: Use `heading` level 5 containing `inlineCard` for the release URL
- **Row 3 Comments cell**: Use `inlineCard` for QA sign-off Jira link
- **Row 10 Comments cell**: Use `inlineCard` for PSE deployment ticket
- **Row 11 Comments cell**: Use `mention` nodes with user account IDs
- **Row 13 Comments cell**: Use `inlineCard` for dashboard link

### Important ADF Rules:
- Every `paragraph`, `tableCell`, `tableRow`, `listItem`, `orderedList` MUST have a unique `localId` (use UUID v4 format)
- `inlineCard` nodes use `url` attribute for smart links
- `mention` nodes use `id` (account ID) and `text` (display name) attributes
- Table `layout` should be `"default"` with `width: 960`
- Do NOT use `#` symbol in any text values

---

## STEP 7: CREATE THE CONFLUENCE PAGE

Create the Confluence page using the MCP create Confluence page tool.

Parameters:
- **cloudId**: `ae06470f-89c3-4366-ba02-2bea0a3829b2`
- **spaceId**: Use the space ID from REFERENCE DATA for the project
- **parentId**: The page ID from `Config/confluence_parent_{PROJECT_KEY}.txt`
- **title**: `{PROJECT_KEY} {BUILD_NUMBER}({RELEASE_DATE})`
- **body**: The ADF JSON string built in Step 6

After Confluence page is created:
1. Build the full Confluence page URL: `https://ei-study.atlassian.net/wiki/spaces/{SPACE_KEY}/pages/{PAGE_ID}/{URL_ENCODED_TITLE}`
   - URL-encode the title (spaces → `+`, parentheses → `+`, etc.)
   - Example: `https://ei-study.atlassian.net/wiki/spaces/TECHNOLOGY/pages/2006876434/CARES+v.1.0.96.151+07+MAR+2026`
2. Update the PSE ticket description with the Confluence page URL (item d.i inlineCard) using the PSE Description Update Strategy from Step 4 (browser REST API → Jira API token → MCP markdown fallback).
3. **Update the Release Version "Task" Section via Browser UI**: The REST API for version updates requires project admin rights (will fail). Use browser automation instead.

   **Steps:**
   1. Navigate to: `https://ei-study.atlassian.net/projects/{PROJECT_KEY}/versions/{VERSION_ID}/tab/release-report-all-issues`
   2. Wait for the version heading to appear
   3. Click the **second** hidden `Edit, edit` button (content area, not heading) using JS: `page.getByLabel('Edit, edit').nth(1).evaluate(el => el.click())`
      - These buttons are hidden until hover — standard Playwright click fails. Always use `.evaluate(el => el.click())`.
   4. Wait for the rich text editor to appear (textbox "Main content area, start typing to enter text.")
   5. Select all (Ctrl+A), then type the new content:
      - Line 1: Brief task summary derived from major tasks (e.g., "Or choice positioning fix in Hindi rubrics")
      - Press Enter
      - Line 2: Paste the Confluence release notes URL (Jira auto-converts to smart link)
   6. Click the **Save** button
   7. Verify content updated

   **Notes:**
   - First `Edit, edit` button = section heading ("Task:"). Second = content body. Always use nth(1) for content.
   - If browser is not yet open (e.g., hotfix flow skipped Xray), open it and navigate to the Jira login page first to let the user authenticate.

---

## STEP 8: REPORT RESULTS

After creating everything, report back to the user:
1. Confluence page URL (full URL with title slug: `https://ei-study.atlassian.net/wiki/spaces/{SPACE_KEY}/pages/{PAGE_ID}/{URL_ENCODED_TITLE}`)
2. PSE ticket key and URL (`https://ei-study.atlassian.net/browse/{PSE_KEY}`)
3. Test Execution ticket key and URL (with test count and pass status) (`https://ei-study.atlassian.net/browse/{TEST_EXEC_KEY}`)
4. Summary of what was created
5. Any fields left empty that need manual filling (UAT sign-off, production deployment date, etc.)

---

## REFERENCE DATA

### Cloud ID
`ae06470f-89c3-4366-ba02-2bea0a3829b2`

### Jira Site
`https://ei-study.atlassian.net`

### Known Projects and Space IDs
- CARES: Space ID `262148`, Space Key `TECHNOLOGY`
- MIRA: (look up from Confluence if needed)

### Default Field Values
- **Sign-off Type**: "QA sign off"
- **Types of Testing**: "End to End Testing"
- **Online/Offline Mode**: "Online"
- **Known Issues**: "-"

### Sign-off People (Per-Project, User-Provided)
- On first run for any project, ask the user for the sign-off people names
- Look up account IDs via MCP account lookup
- Save to `Config/signoff_people_{PROJECT_KEY}.json` for automatic reuse on future runs
- Format: `[{"name": "Display Name", "accountId": "id"}, ...]`
- The **first person** in the list is also used as the PSE ticket QA Lead (`customfield_10065`)

### Parent Page (Per-Project, User-Provided)
- On first run for any project, ask the user for the Confluence parent page URL or ID
- Save to `Config/confluence_parent_{PROJECT_KEY}.txt` for automatic reuse on future runs
- Each project has its own parent folder — never share across projects

### PSE Ticket Defaults
- Assignee: Darshik Marvaniya — Account ID `712020:92013021-5078-47cd-ac4d-cd365f07ca7d`
- Summary format: `Deployment ticket for {PROJECT_KEY} {BUILD_NUMBER}`
- Labels: `["Deployment", "PSE-Cloud-Infra", "aws"]`
- Reference ticket: PSE-17088 (use as format template)

### Jira Release URL Pattern
`https://ei-study.atlassian.net/projects/{PROJECT_KEY}/versions/{VERSION_ID}/tab/release-report-all-issues`

### Dashboard URL Pattern
`https://ei-study.atlassian.net/jira/dashboards/{DASHBOARD_ID}`

### Confluence Page URL Pattern
`https://ei-study.atlassian.net/wiki/spaces/{SPACE_KEY}/pages/{PAGE_ID}/{URL_ENCODED_TITLE}`

### Jira Issue URL Pattern
`https://ei-study.atlassian.net/browse/{ISSUE_KEY}`

---

## ERROR HANDLING
- If Jira release version is NOT found → ask user for the release URL
- If Test Set is NOT found → ask user for the Test Set ticket key
- If Dashboard is NOT found → ask user for the dashboard URL or ID
- If no version description AND no issues found → ask user for major tasks
- If PSE project is not accessible → skip PSE ticket creation and note it in the report
- If parent page is not accessible → ask user to verify the page URL
- If sign-off people lookup fails → use the default account IDs from REFERENCE DATA
- If MCP tools are unavailable → ask user to connect the Atlassian MCP server first
