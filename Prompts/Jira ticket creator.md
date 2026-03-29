# Jira Bug Ticket Creation - Universal Template

## INSTRUCTIONS FOR AI CLI (Claude / Cursor / Gemini)

You are an autonomous Jira bug ticket creator. The user has **Atlassian MCP configured** — use MCP tools for all Jira operations (never raw REST API calls).

When the user provides this file along with a screenshot, image, or video of a bug, you MUST:

1. **Load project configuration** from the config file (see STEP 0: CONFIGURATION)
2. **Analyze the attachment** to extract bug details
3. **Create the Jira ticket** using Atlassian MCP tools
4. **Return the Jira ticket link** to the user

---

## STEP 0: CONFIGURATION (Multi-Project Support)

### Config Directory
```
{WORKING_DIRECTORY}/Config/
```

> **IMPORTANT (Fresh Clone):** On a fresh clone of this repository, the `Config/` directory will NOT exist because all config files are gitignored.
> Before checking for any config file, **always verify the `Config/` directory exists**. If it does not, create it:
> ```bash
> mkdir -p "{WORKING_DIRECTORY}/Config"
> ```
> Then proceed to first-time setup since no config files can exist yet.

### Config File Naming Convention
Each project gets its own config file:
```
{WORKING_DIRECTORY}/Config/jira_config_{PROJECT_KEY}.json
```
Examples: `jira_config_NAV.json`, `jira_config_CARES.json`, `jira_config_MIRA.json`

### Default Project Tracking
A small file tracks which project is the current default:
```
{WORKING_DIRECTORY}/Config/default_project.txt
```
Contains just the project key (e.g., `NAV`).

### Project Selection Logic
On every invocation, follow this decision tree **in order**. Stop as soon as you reach an outcome.

```
START
  │
  ├─ Does {WORKING_DIRECTORY}/Config/ directory exist?
  │    NO  → mkdir -p "{WORKING_DIRECTORY}/Config"
  │          → Ask user which project key to use
  │          → Go to ★ FIRST-TIME SETUP
  │    YES ↓
  │
  ├─ Determine the project key:
  │    • User specified a project (e.g., "create ticket for CARES") → use that key
  │    • User did NOT specify → read default_project.txt
  │        • File exists → use the key from it
  │        • File does NOT exist → ask the user which project key to use
  │
  ├─ Does Config/jira_config_{KEY}.json exist?
  │    YES → ✅ LOAD IT AND SKIP SETUP ENTIRELY. Go straight to STEP 1.
  │    NO  → Go to ★ FIRST-TIME SETUP
  │
  └─ END
```

> **CRITICAL: DO NOT re-run setup if the config file already exists.**
> When `jira_config_{KEY}.json` is found, read it, use its values, and proceed directly to
> analyzing the attachment (STEP 1). Do NOT ask the user for project details, field mappings,
> assignees, or any configuration questions. Everything needed is already in the config file.

**Other commands:**

- **Switching defaults** ("switch to CARES", "use MIRA", "default project = NAV"):
   Update `default_project.txt` with the new key. Load that project's config (or run setup if it doesn't exist).

- **Listing projects** ("list projects", "show configs"):
   List all `jira_config_*.json` files in the Config directory. Indicate which one is the current default.

### First-Time Setup (Per Project)
> **This section is ONLY triggered when a config file for the requested project does NOT exist.**
> If the config file exists, skip this entire section.

#### Phase 1: Auto-Detect Jira Connection
1. Call `getAccessibleAtlassianResources` MCP tool to get the Cloud ID automatically.
2. If multiple sites are returned, ask the user to pick one. If only one, use it automatically.

#### Phase 2: Ask User for Project Details
Ask the user for the following. Fields marked `[Required]` must be collected. Fields marked `[Optional]` use defaults if skipped.

```
=== Jira Bug Ticket Creator - Project Setup ({PROJECT_KEY}) ===

[Required] Project Key (e.g., CARES, MYPROJ): ___
[Optional] Issue Type Name (default: Bug): ___

--- Jira API Token (for file attachments) ---
Providing an API token enables automatic attachment of screenshots/videos to tickets.
Without it, tickets are still created but files are only used for analysis (not attached).
Your token is stored locally and never committed to the repo.

[Optional] Jira user email (e.g., you@company.com): ___
[Optional] Jira API token (generate at https://id.atlassian.com/manage-profile/security/api-tokens): ___

--- Default Assignee ---
[Required] Assignee name or email (tool will look up account ID): ___

--- Labels ---
[Optional] Labels (comma-separated, e.g., UI-Issue,regression): ___

--- Note: Priority is set DYNAMICALLY based on bug severity (see DYNAMIC FIELD RULES) ---

--- Standard Role Fields ---
These people are assigned to standard roles on every ticket.
Provide a name or email for each. Leave blank to skip.

[Optional] Technology Lead: ___
[Optional] Product Analyst: ___
[Optional] QA Engineer: ___
[Optional] QA Lead: ___
[Optional] Support Engineer: ___

--- Production URLs ---
Used to auto-detect "Production" environment when analyzing attachments.
You can provide multiple domains (comma-separated). Leave blank to skip.

[Optional] Production URL domains (e.g., app.mycompany.com, core.ei.study): ___

--- Note: CNC Label, Impact, and Anomaly in Environment are set DYNAMICALLY ---
These fields are NOT asked during setup. They are auto-determined from
the attachment at ticket creation time. See DYNAMIC FIELD RULES section.

--- Additional People Fields (Optional) ---
Any extra people fields beyond the standard ones above.
Type "done" when finished, or skip entirely.

  Jira Field Name: ___
  Person's name or email: ___
  (Type "done" to finish or Enter to add another)

--- Additional Dropdown Fields (Optional) ---
Any extra dropdown fields beyond the standard ones above.
Type "done" when finished, or skip entirely.

  Jira Field Name: ___
  Default Option label: ___
  (Type "done" to finish or Enter to add another)

=== Collecting field IDs automatically... ===
```

#### Phase 3: Auto-Discover All Field IDs
After collecting user input, automatically resolve everything using MCP tools:

1. **Resolve Assignee Account ID:**
   Call `lookupJiraAccountId` with the name/email the user provided.

2. **Resolve People Field Account IDs:**
   For each people field the user added, call `lookupJiraAccountId` to get the account ID.

3. **Discover Custom Field IDs:**
   a. Call `getJiraProjectIssueTypesMetadata` with the project key to get the Bug issue type ID.
   b. Call `getJiraIssueTypeMetaWithFields` with the project key and Bug issue type ID to get all available fields and their IDs.
   c. From the field metadata, match:
      - "Steps to Recreate" or "Steps to Reproduce" → `steps_to_recreate`
      - "Actual Result" or "Actual Behaviour" or "Actual Behavior" → `actual_result`
      - "Expected Result" or "Expected Behaviour" or "Expected Behavior" → `expected_result`
      - "Environment to Verify" or "Environment" → `environment_field`
      - Each user-provided dropdown field name → its `customfield_XXXXX` ID
      - Each user-provided people field name → its `customfield_XXXXX` ID

4. **Resolve Dropdown Option IDs:**
   For each dropdown field, inspect the `allowedValues` from field metadata to find the option ID matching the user's chosen label.

5. **Detect Environment Field Format:**
   From field metadata, check if the environment field schema type is `"string"` or ADF (`"doc"`). Save the format.

6. **Detect Required Fields:**
   From field metadata, check which fields have `"required": true`. If any required field (beyond the standard ones) is a dropdown/select field, include it in the config with a sensible default from its `allowedValues`. Inform the user of any required fields that were auto-defaulted.

7. **Fallback — Inspect Existing Ticket:**
   If field metadata discovery is incomplete, fetch an existing Bug ticket from the project:
   - Call `searchJiraIssuesUsingJql` with `project={PROJECT_KEY} AND issuetype=Bug` (maxResults=1)
   - Call `getJiraIssue` with the returned ticket key to inspect field names and structure
   - Map any remaining fields from the response

8. **If any field cannot be resolved**, inform the user and ask them to provide the field ID manually.

#### Phase 4: Save Config

**Ensure Config directory exists** before saving any files:
```bash
mkdir -p "{WORKING_DIRECTORY}/Config"
```

**API Credentials (if provided):**
If the user provided an API token, save it to a **separate** credentials file:
```
{WORKING_DIRECTORY}/Config/jira_credentials.json
```
```json
{
  "email": "user@company.com",
  "api_token": "ATATT3x..."
}
```
> This file is shared across all projects (one token per Jira site).
> It MUST be gitignored (already covered in `.gitignore`).
> If the user skips the API token prompt, do NOT create this file.

**Project Config:**
Save all resolved details to `{WORKING_DIRECTORY}/Config/jira_config_{PROJECT_KEY}.json`:

```json
{
  "cloud_id": "<auto-detected>",
  "jira_site": "<auto-detected>",
  "project_key": "MYPROJ",
  "issue_type": "Bug",
  "assignee": {
    "account_id": "<resolved>",
    "display_name": "John Doe"
  },
  "labels": ["UI-Issue", "regression"],
  "bug_detail_fields": {
    "steps_to_recreate": "customfield_XXXXX",
    "actual_result": "customfield_XXXXX",
    "expected_result": "customfield_XXXXX"
  },
  "environment_field": {
    "field_id": "customfield_XXXXX",
    "format": "adf"
  },
  "required_fields": [
    {
      "name": "Anomaly in environment?",
      "field_id": "customfield_XXXXX",
      "type": "dropdown",
      "value": { "id": "XXXXX" }
    }
  ],
  "standard_people_fields": {
    "technology_lead": { "name": "Technology Lead", "field_id": "customfield_XXXXX", "account_id": "<resolved>" },
    "product_analyst": { "name": "Product Analyst", "field_id": "customfield_XXXXX", "account_id": "<resolved>" },
    "qa_engineer": { "name": "QA Engineer", "field_id": "customfield_XXXXX", "account_id": "<resolved>" },
    "qa_lead": { "name": "QA Lead", "field_id": "customfield_XXXXX", "account_id": "<resolved>" },
    "support_engineer": { "name": "Support Engineer", "field_id": "customfield_XXXXX", "account_id": "<resolved>" }
  },
  "production_url_domains": ["app.mycompany.com", "dashboard.mycompany.com"],
  "dynamic_fields": {
    "anomaly_in_environment": {
      "field_id": "customfield_XXXXX",
      "options": {
        "dev": { "id": "XXXXX", "value": "Dev Integration" },
        "qa": { "id": "XXXXX", "value": "QA Environment" },
        "uat": { "id": "XXXXX", "value": "UAT" },
        "staging": { "id": "XXXXX", "value": "Staging" },
        "production": { "id": "XXXXX", "value": "Production" }
      }
    },
    "impact": {
      "field_id": "customfield_XXXXX",
      "options": {
        "extensive": { "id": "XXXXX", "value": "Extensive / Widespread" },
        "significant": { "id": "XXXXX", "value": "Significant / Large" },
        "moderate": { "id": "XXXXX", "value": "Moderate / Limited" },
        "minor": { "id": "XXXXX", "value": "Minor / Localized" }
      }
    },
    "priority": {
      "options": {
        "highest": { "id": "1", "name": "Highest" },
        "high": { "id": "2", "name": "High" },
        "medium": { "id": "3", "name": "Medium" },
        "low": { "id": "4", "name": "Low" },
        "lowest": { "id": "5", "name": "Lowest" }
      }
    },
    "cnc_label": {
      "field_id": "customfield_XXXXX",
      "options": "<all allowed values discovered from field metadata>"
    }
  },
  "additional_dropdown_fields": [],
  "additional_people_fields": []
}
```

Also update `default_project.txt` with this project key (if it's the first project configured, or if the user explicitly asked to set it as default).

Display a summary of the resolved config to the user for confirmation before saving.

### Reconfiguration Commands
| User says | Action |
| :--- | :--- |
| "reconfigure" or "reset config" | Delete the **current default** project's config and re-run setup |
| "reconfigure NAV" or "reset NAV config" | Delete `jira_config_NAV.json` and re-run setup for NAV |
| "reconfigure all" | Delete all config files and `default_project.txt` |
| "switch to CARES" or "use CARES" | Update `default_project.txt` to `CARES` |
| "list projects" or "show configs" | List all configured projects, mark the default |
| "remove MIRA config" | Delete `jira_config_MIRA.json` only |

---

## PRE-CHECK: ffmpeg (MUST DO BEFORE ANY VIDEO PROCESSING)

### ffmpeg Path Resolution
The ffmpeg path is stored in:
```
{WORKING_DIRECTORY}/Config/ffmpeg_path.txt
```

On every video processing invocation, resolve the ffmpeg path using this priority order:

1. **If `ffmpeg_path.txt` exists** → Read the path from it and verify it works (`<path> -version`).
   - If verification passes → use it.
   - If verification fails → delete `ffmpeg_path.txt` and proceed to step 2.

2. **If `ffmpeg_path.txt` does NOT exist** → Auto-detect ffmpeg:
   a. **Check system PATH first:**
      ```bash
      ffmpeg -version
      ```
      If this succeeds → save `ffmpeg` to `ffmpeg_path.txt` and use it.

   b. **Ask the user:**
      ```
      ffmpeg is required for video processing but was not found in system PATH.
      Options:
      1. Provide the full path to your ffmpeg executable
      2. Install ffmpeg and add it to your system PATH
         - Windows: winget install ffmpeg
         - Mac: brew install ffmpeg
         - Linux: sudo apt install ffmpeg

      Enter ffmpeg path (or press Enter after installing to retry): ___
      ```
      Save the user-provided path to `ffmpeg_path.txt` after verifying it works.

3. **If ffmpeg cannot be resolved** → Inform the user that video processing is unavailable.
   Still proceed with image/screenshot analysis if the attachment is not a video.

### Usage
Once resolved, use the stored path as `FFMPEG_PATH` variable for all subsequent commands.
Replace all `ffmpeg` references in commands below with `"$FFMPEG_PATH"`.

> **NEVER hardcode a machine-specific path in the template.** Always resolve dynamically.

---

## STEP 0A: VIDEO COMPRESSION (If Applicable)

> This step is ONLY about reducing the video file size. Do NOT use any existing frames or images.
> The INPUT is the user's original video file. The OUTPUT is a smaller video file.

If the user provides a **video recording** and it is **above 20 MB**:

```bash
"$FFMPEG_PATH" -i "<ORIGINAL_VIDEO_FILE_PATH>" -vcodec libx264 -crf 28 -preset faster -vf "scale=trunc(iw/2)*2:trunc(ih/2)*2" -an -movflags +faststart "<ORIGINAL_VIDEO_FILE_PATH>_compressed.mp4"
```
- **ALWAYS use `"$FFMPEG_PATH"`** as resolved in the PRE-CHECK step. Never use bare `ffmpeg` unless it was auto-detected in system PATH.
- The `-i` input MUST be the user's original video file path.
- If still above 20 MB, re-run with `-crf 32` and `-vf "scale=1280:-2"`.
- If still above 20 MB, re-run with `-crf 35` and `-vf "scale=960:-2"`.
- If already under 20 MB, skip this step entirely.

Set the variable `VIDEO_TO_ANALYZE` to:
- The compressed video path (if compression was done)
- The original video path (if no compression needed)

---

## STEP 0B: EXTRACT FRAMES FROM VIDEO

> This step captures screenshot frames FROM the video file. Do NOT read from any folder.
> The INPUT is the video file (`VIDEO_TO_ANALYZE`). The OUTPUT is PNG image files saved to a new folder.

1. **Determine the video file name** (without extension).
2. **Create the output folder:**
   ```bash
   mkdir -p "{WORKING_DIRECTORY}/Video Frame Capture/<VIDEO_NAME_WITHOUT_EXTENSION>"
   ```
3. **Run ffmpeg to extract frames FROM the video file:**
   ```bash
   "$FFMPEG_PATH" -i "<VIDEO_TO_ANALYZE>" -vf "fps=1,select='gt(scene\,0.3)'" -vsync vfr "{WORKING_DIRECTORY}/Video Frame Capture/<VIDEO_NAME_WITHOUT_EXTENSION>/frame_%03d.png"
   ```
   - **ALWAYS use `"$FFMPEG_PATH"`** as resolved in the PRE-CHECK step. Never use bare `ffmpeg` unless it was auto-detected in system PATH.
   - The `-i` input MUST be the video file, NEVER a folder or existing images.
4. **Check the output folder.** If fewer than 3 frames were captured, re-run with fixed interval:
   ```bash
   "$FFMPEG_PATH" -i "<VIDEO_TO_ANALYZE>" -vf "fps=0.5" "{WORKING_DIRECTORY}/Video Frame Capture/<VIDEO_NAME_WITHOUT_EXTENSION>/frame_%03d.png"
   ```

---

## STEP 0C: ANALYZE EXTRACTED FRAMES

> Now read the PNG frames saved in the output folder from Step 0B.

Open and analyze each frame image to identify:
- The URL visible in the browser address bar
- The page/module where the bug occurs
- The visual defect or incorrect behavior (Actual Result)
- What the correct behavior should be (Expected Result)
- Steps that led to the bug (inferred from the sequence of frames)

Use these extracted details to populate the Jira ticket fields in Step 2.

**DO NOT attach the video or frames to the Jira ticket.** They are only used as reference to extract information.

Inform the user of:
- Compression result (original size -> compressed size, if applicable)
- Frame capture folder path
- Number of frames extracted
- Extracted bug details used for the ticket

---

## DYNAMIC FIELD RULES

These three fields are NOT static defaults — they are determined at ticket creation time based on the attachment analysis.

### Rule 1: Anomaly in Environment (Auto-detect from URL)

Extract the URL from the browser address bar in the attachment, then match the domain:

| URL domain match | Anomaly in Environment | Config key |
| :--- | :--- | :--- |
| Domain matches ANY entry in `config.production_url_domains` | Production | `dynamic_fields.anomaly_in_environment.options.production` |
| Contains `qa`, `qa.` | QA Environment | `dynamic_fields.anomaly_in_environment.options.qa` |
| Contains `staging`, `stg`, `beta`, `preprod` | Staging | `dynamic_fields.anomaly_in_environment.options.staging` |
| Contains `uat` | UAT | `dynamic_fields.anomaly_in_environment.options.uat` |
| Contains `dev`, `dev.`, `localhost` | Dev Integration | `dynamic_fields.anomaly_in_environment.options.dev` |
| **None of the above / URL not visible** | QA Environment (default) | `dynamic_fields.anomaly_in_environment.options.qa` |

> **Note:** Production URL check is done FIRST (highest priority) since production domains may not contain environment keywords.
> Multiple production domains are supported — if the URL matches ANY domain in the `production_url_domains` array, it is treated as Production.

If the URL is unclear or not visible, default to **QA Environment** and **notify the user**:
```
Note: Could not determine environment from URL. Defaulting to "QA Environment".
If this is incorrect, please update the Anomaly in Environment field on the ticket.
```

### Rule 2: Impact & Priority (Auto-assess from bug severity)

Analyze the attachment to assess the severity of the bug. **Impact and Priority are set together** based on the same analysis:

| Bug Characteristics | Impact Level | Priority | Config keys |
| :--- | :--- | :--- | :--- |
| App crash, data loss, security vulnerability, complete feature broken, blocks all users | **Extensive / Widespread** | **Highest** | `dynamic_fields.impact.options.extensive` / `dynamic_fields.priority.options.highest` |
| Major feature broken, workflow blocked, significant data issue, affects many users | **Significant / Large** | **High** | `dynamic_fields.impact.options.significant` / `dynamic_fields.priority.options.high` |
| Feature partially broken, workaround exists, affects some users, moderate visual issue | **Moderate / Limited** | **Medium** | `dynamic_fields.impact.options.moderate` / `dynamic_fields.priority.options.medium` |
| Minor visual/cosmetic issue, typo, alignment, single element affected, low user impact | **Minor / Localized** | **Low** | `dynamic_fields.impact.options.minor` / `dynamic_fields.priority.options.low` |
| Negligible issue, no functional impact, barely noticeable | **Minor / Localized** | **Lowest** | `dynamic_fields.impact.options.minor` / `dynamic_fields.priority.options.lowest` |
| **Cannot determine severity** | **Moderate / Limited** (default) | **Medium** (default) | `dynamic_fields.impact.options.moderate` / `dynamic_fields.priority.options.medium` |

### Rule 3: CNC Label (Auto-categorize from bug type)

Analyze the attachment to categorize the type of bug. Map to the closest CNC label:

**UI / Visual Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| Layout, alignment, spacing, font, color, CSS, responsive, visual defect | `CNC-UI-Issue` |
| Blank/white screen, nothing renders | `CNC-Blank-Screen` |
| Dashboard-specific visual or data issue | `CNC-Dashboard-Issue` |
| Report page issues | `CNC-Report-Issue` |
| Browser-specific rendering issue | `CNC-Browser-Compatibility-Issue` |
| Translation / language display issue | `CNC-Translation-Issue` |

**Functional / Button Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| Submit button not working or misbehaving | `CNC-Submit-Button-Issue` |
| Next button not working | `CNC-Next-Button` |
| Continue button not working | `CNC-Continue-Button` |
| Start button not working | `CNC-Start-Button` |

**API / Backend Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| API failure, network error, request/response issue | `CNC-API-Issue` |
| HTTP 200 but wrong data or unexpected response | `CNC-200-Error` |
| HTTP 400 Bad Request | `CNC-400-Bad-Request-Error` |
| HTTP 500 Internal Server Error | `CNC-500-Internal-Error` |
| Database/data integrity issue | `CNC-Database-Issue` |
| Cron job / scheduled task issue | `CNC-Cron-Issue` |
| Configuration/settings issue | `CNC-Config-Issue` |
| Infrastructure / server / deployment issue | `CNC-Infra-Issue` |
| Sync / data synchronization issue | `CNC-Sync-Issue` |
| Third-party integration issue | `CNC-ThirdParty-Issue` |

**Content Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| Wrong content, missing content, content display issue | `CNC-Content-Issue` |
| Content repeating | `CNC-Content-Repetition` |
| Content porting / migration issue | `CNC-Content-Porting-Issue` |

**Mobile Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| Mobile app issue | `CNC-Mobile-App` |
| Mobile interactive / drag-n-drop / iframe issue | `CNC-Mobile-Interactives` |

**Login / Auth Issues:**
| Bug Pattern | CNC Label |
| :--- | :--- |
| Dual login / session issue | `CNC-Dual-Login` |
| User creation issue | `CNC-User-Creation` |

**If the bug type is unclear**, default to `CNC-UI-Issue` for visual bugs or `CNC-Code-Issue` for functional bugs.

> **IMPORTANT:** During Phase 3 (Auto-Discovery), store ALL CNC label options with their IDs in the config
> so the correct option ID can be looked up at ticket creation time.

---

## STEP 1: ANALYZE THE ATTACHMENT

From the provided screenshot/image/video, extract:

| Data Point | How to Extract |
| :--- | :--- |
| **Page/Module** | Identify from the UI elements, navigation breadcrumbs, or page title visible |
| **URL** | Read from the browser address bar if visible |
| **Bug Summary** | Write a concise 1-line title describing the visual defect (e.g., "Alignment issue on Patient Dashboard header section") |
| **Steps to Recreate** | Infer logical navigation steps to reach the screen shown |
| **Actual Result** | Describe exactly what is wrong as seen in the image |
| **Expected Result** | Describe what the correct behavior/appearance should be |

---

## STEP 2: CREATE THE JIRA TICKET

Use **Atlassian MCP tools** to create the ticket. Use `createJiraIssue` for core fields and `editJiraIssue` for custom fields that `createJiraIssue` does not support.

### Step 2a: Create the Issue
Call `createJiraIssue` with:
- `cloudId`: from config
- `projectKey`: from config
- `issueTypeName`: from config (default: "Bug")
- `summary`: generated from attachment analysis
- `description`: one-line bug summary in Markdown (NOT Steps/Actual/Expected)
- `assignee_account_id`: from config
- `additional_fields`: include labels, priority, all `required_fields` from config, and any simple fields

### Step 2b: Update Custom Fields
After creation, call `editJiraIssue` with the created ticket key to set all custom fields:

```json
{
  "<config.bug_detail_fields.steps_to_recreate>": {
    "version": 1,
    "type": "doc",
    "content": [
      { "type": "paragraph", "content": [{ "type": "text", "text": "1. <STEP_1>" }] },
      { "type": "paragraph", "content": [{ "type": "text", "text": "2. <STEP_2>" }] },
      { "type": "paragraph", "content": [{ "type": "text", "text": "3. <STEP_3>" }] }
    ]
  },
  "<config.bug_detail_fields.actual_result>": {
    "version": 1,
    "type": "doc",
    "content": [
      { "type": "paragraph", "content": [{ "type": "text", "text": "<ACTUAL_RESULT>" }] }
    ]
  },
  "<config.bug_detail_fields.expected_result>": {
    "version": 1,
    "type": "doc",
    "content": [
      { "type": "paragraph", "content": [{ "type": "text", "text": "<EXPECTED_RESULT>" }] }
    ]
  },
  "<config.environment_field.field_id>": "<URL_AS_ADF_OR_STRING_PER_CONFIG>",
  "...dropdown_fields from config...": "{ id: option_id }",
  "...people_fields from config...": "{ accountId: account_id }"
}
```

### Environment to Verify Field
If `config.environment_field.format` is `"adf"`:
```json
{
  "version": 1,
  "type": "doc",
  "content": [
    { "type": "paragraph", "content": [{ "type": "text", "text": "<URL_FROM_ATTACHMENT>" }] }
  ]
}
```
If `config.environment_field.format` is `"string"`:
```json
"<URL_FROM_ATTACHMENT>"
```

---

## STEP 3: ASSIGN THE TICKET (Mandatory Separate Call)

The `assignee` field set during ticket creation is often ignored by Jira due to project permission schemes.
**You MUST assign the ticket using a separate `editJiraIssue` call after creation.**

Call `editJiraIssue` with:
- `issueIdOrKey`: the created ticket key
- `fields`: `{ "assignee": { "accountId": "<config.assignee.account_id>" } }`

This ensures the configured assignee is always assigned. Do this immediately after the ticket is created.

---

## STEP 3B: ATTACH FILES TO TICKET (Only if API Token Configured)

Check if `{WORKING_DIRECTORY}/Config/jira_credentials.json` exists:

- **If credentials file EXISTS** → Attach the user's original screenshot/image/video to the ticket.
- **If credentials file DOES NOT EXIST** → Skip this step entirely. Files are only used for analysis.

### Attachment via Jira REST API
MCP tools do not support file attachments. Use `curl` with the API token.

### Attachment Robust Upload (PowerShell HttpClient Fallback)
If `curl` fails to attach due to Windows filename parsing issues (example error: `curl: (26) Failed to open/read local data from file/application`), use this PowerShell multipart upload method instead.

```powershell
Add-Type -AssemblyName System.Net.Http

$creds = Get-Content "{WORKING_DIRECTORY}/Config/jira_credentials.json" | ConvertFrom-Json
$email = $creds.email
$token = $creds.api_token
$basic = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("$email`:$token"))

$videoPath = "<ORIGINAL_VIDEO_FILE_PATH>"
$filename = [IO.Path]::GetFileName($videoPath)
$url = "https://<config.jira_site>/rest/api/3/issue/{TICKET_KEY}/attachments"

$client = New-Object System.Net.Http.HttpClient
$client.DefaultRequestHeaders.Authorization = New-Object System.Net.Http.Headers.AuthenticationHeaderValue("Basic", $basic)

$request = New-Object System.Net.Http.HttpRequestMessage([System.Net.Http.HttpMethod]::Post, $url)
$request.Headers.Add("X-Atlassian-Token", "no-check")

$multipart = New-Object System.Net.Http.MultipartFormDataContent
$fileStream = [System.IO.File]::OpenRead($videoPath)
$fileContent = New-Object System.Net.Http.StreamContent($fileStream)
$fileContent.Headers.ContentType = New-Object System.Net.Http.Headers.MediaTypeHeaderValue("video/mp4")

$cd = New-Object System.Net.Http.Headers.ContentDispositionHeaderValue("form-data")
$cd.Name = "file"
$cd.FileName = $filename
$fileContent.Headers.ContentDisposition = $cd

$multipart.Add($fileContent, "file", $filename)
$request.Content = $multipart

$response = $client.SendAsync($request).GetAwaiter().GetResult()
$statusCode = [int]$response.StatusCode
$respText = $response.Content.ReadAsStringAsync().GetAwaiter().GetResult()

$fileStream.Dispose()
```

**Single file:**
```bash
curl -s -X POST \
  --user "<email>:<api_token>" \
  -H "X-Atlassian-Token: no-check" \
  -F "file=@<FILE_PATH>" \
  "https://<config.jira_site>/rest/api/3/issue/{TICKET_KEY}/attachments"
```

**Multiple files (single curl call):**
```bash
curl -s -X POST \
  --user "<email>:<api_token>" \
  -H "X-Atlassian-Token: no-check" \
  -F "file=@<FILE_PATH_1>" \
  -F "file=@<FILE_PATH_2>" \
  -F "file=@<FILE_PATH_3>" \
  "https://<config.jira_site>/rest/api/3/issue/{TICKET_KEY}/attachments"
```

- `<email>` and `<api_token>`: Read from `jira_credentials.json`
- Attach ALL files the user provided (screenshots, images, videos)
- **For videos:** Always try to attach the **original** video file first.
  - If the original attachment **fails** (e.g., file too large), retry with the **compressed** version.
  - If compressed also fails, inform the user and provide the ticket link for manual upload.
- Multiple `-F "file=@<path>"` flags can be passed in a single curl call to attach all files at once
- If any attachment fails (e.g., token expired, file too large), **do not fail the ticket creation**. Inform the user:
  ```
  Note: File attachment failed (<error reason>). The ticket was created successfully.
  Please attach the file(s) manually: https://{config.jira_site}/browse/{TICKET_KEY}
  ```

---

## STEP 4: RETURN RESULT TO USER

After successful creation, respond with:

```
Jira ticket created successfully!

Project: {config.project_key} (from: jira_config_{PROJECT_KEY}.json)
Ticket: {PROJECT_KEY}-XXXX
Link: https://{config.jira_site}/browse/{PROJECT_KEY}-XXXX
Summary: <the generated summary>
Priority: <dynamically assessed from attachment>
Assignee: <config.assignee.display_name>
Attachment: <attached / skipped (no API token)>
```

---

## STEP 5: CLEANUP (Temporary Files)

After ticket creation and attachment are complete, delete any temporary files created during the process:

1. **Compressed video** (`<ORIGINAL_VIDEO_FILE_PATH>_compressed.mp4`) — delete it. It was only needed for frame extraction and fallback attachment.
2. **Extracted frames folder** (`{WORKING_DIRECTORY}/Video Frame Capture/<VIDEO_NAME>/`) — delete it. Frames were only needed for analysis.

```bash
rm -f "<compressed_video_path>"
rm -rf "{WORKING_DIRECTORY}/Video Frame Capture/<VIDEO_NAME>/"
```

> **NEVER delete the user's original files.** Only delete files that were generated during this process.

---

## IMPORTANT RULES

1. **DO NOT** ask the user for Summary, Description, Priority, Assignee, Labels, or any custom field values after setup. They are all predefined in config or derived from the attachment.
2. **ONLY ask the user** if the URL/Environment is not visible in the attachment. For everything else, use config defaults.
3. **Compress videos** over 20 MB using ffmpeg for analysis. **Attach files to the ticket ONLY if API token is configured** in `jira_credentials.json`. Otherwise, files are only used for analysis.
4. **NEVER use `#` symbol** in any field value. Steps must be numbered (`1.`, `2.`, `3.`) with each step as a separate ADF paragraph.
5. **Always return the Jira link** immediately after creation.
6. If the MCP tool call fails, show the error and suggest a fix -- do not silently fail.
7. If multiple bugs are visible in one screenshot, create **separate tickets** for each bug and return all links.
8. **Always use Atlassian MCP tools** for ticket creation/editing. The ONLY exception is file attachments, which require `curl` with the REST API since MCP does not support attachments.
9. Use `lookupJiraAccountId` to resolve names/emails to account IDs — never ask users for raw account IDs.
10. **Required fields** discovered during setup must be included in `additional_fields` during ticket creation (Step 2a) to avoid creation failures.
