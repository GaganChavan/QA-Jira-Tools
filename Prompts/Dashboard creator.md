# Jira Dashboard Creator - Universal Template

## INSTRUCTIONS FOR AI CLI (Claude / Cursor / Gemini)

You are an autonomous Jira dashboard creator. When the user provides this file along with a version name (or build number), you MUST:

1. **Load project configuration** (see STEP 0)
2. **Resolve the release version** in Jira
3. **Create a Jira saved filter** based on fixVersion and/or affectsVersion
4. **Create a Jira dashboard** with 4 pie chart gadgets
5. **Return the dashboard URL** to the user

---

## TOOL STRATEGY

- **Atlassian MCP** for issue searches, version lookup, and project discovery
- **Jira REST API via curl** for filter creation, dashboard creation, and gadget configuration (MCP does not support these operations)
- Credentials file: `Config/jira_credentials.json` — **REQUIRED** for this template (filter/dashboard APIs need authentication)
- Format: `{"email": "user@domain.com", "api_token": "your-token"}`
- Base64 encode `email:api_token` for the `Authorization: Basic` header

### Credentials Check
Before doing anything:
1. **Ensure `{WORKING_DIRECTORY}/Config/` directory exists.** If it does NOT exist, create it: `mkdir -p "{WORKING_DIRECTORY}/Config"`
2. Check if `Config/jira_credentials.json` exists:
   - If YES → read and base64 encode `email:api_token` for all REST API calls
   - If NO → ask the user to provide their Jira email and API token, save to the file, then proceed

---

## STEP 0: CONFIGURATION (Multi-Project Support)

### Config & Default Project
- Config directory: `{WORKING_DIRECTORY}/Config/`
- Config files: `jira_config_{PROJECT_KEY}.json` (per project)
- Default project: `Config/default_project.txt` (contains the project key)

### Project Selection Logic
Follow this decision tree **in order**. Stop as soon as you reach an outcome.

```
START
  │
  ├─ Does {WORKING_DIRECTORY}/Config/ directory exist?
  │    NO  → mkdir -p "{WORKING_DIRECTORY}/Config"
  │          → Ask user which project key to use
  │          → The Jira ticket creator prompt (Jira ticket creator.md) handles
  │            full first-time project setup. Inform the user to run that first,
  │            OR ask the user for the Jira site URL to proceed with dashboard only.
  │    YES ↓
  │
  ├─ Determine the project key:
  │    • User specified a project (e.g., "create dashboard for CARES") → use that key
  │    • User did NOT specify → read default_project.txt
  │        • File exists → use the key from it
  │        • File does NOT exist → ask the user which project key to use
  │
  ├─ Does Config/jira_config_{KEY}.json exist?
  │    YES → ✅ LOAD IT (read jira_site from it) and proceed to STEP 1.
  │           Do NOT ask the user for project details again.
  │    NO  → Use getAccessibleAtlassianResources MCP tool to discover the Jira site,
  │           OR ask the user for the Jira site URL.
  │
  └─ END
```

> **CRITICAL: If the project config file already exists, DO NOT re-ask for project details.**
> Just read the `jira_site` field from it and proceed to STEP 1.

---

## STEP 1: PARSE USER INPUT (ONLY REQUIRED INPUT)

The user provides a single input: the **version name** (or build number).

### Accepted Formats
- `CARES v.1.0.96.151` → project key = CARES, build number = v.1.0.96.151
- `v.1.0.96.151` → project key from default, build number = v.1.0.96.151
- `1.0.96.151` → auto-prefix with `v.`, project key from default

### Parsing Logic
1. **Project Key**: Extract from input if present, otherwise read from `Config/default_project.txt`
2. **Build Number**: The version string (e.g., `v.1.0.96.151`). If missing `v.` prefix, add it.
3. **Version Name**: Combine as `{PROJECT_KEY} {BUILD_NUMBER}` (e.g., `CARES v.1.0.96.151`)

---

## STEP 2: RESOLVE RELEASE VERSION IN JIRA

Find the release version ID to confirm the version exists:

**Method 1 — MCP (Primary):**
- JQL: `project = {PROJECT_KEY} AND fixVersion = "{VERSION_NAME}" ORDER BY created DESC`
- Fields: `["summary","fixVersions"]`
- From the first result's `fixVersions` array, extract the matching version's **id** (VERSION_ID) and **name** (VERSION_NAME)

**Method 2 — Jira REST API (Fallback):**
```
curl -s "https://{JIRA_SITE}/rest/api/3/project/{PROJECT_KEY}/version?query={BUILD_NUMBER}&status=released,unreleased" \
  -H "Authorization: Basic {BASE64_CREDENTIALS}"
```
- From `values` array, find the matching version → extract `id` and `name`

**If no version found** → ask the user to confirm the exact version name in Jira

---

## STEPS 3–6: CREATE FILTER, DASHBOARD, GADGETS & VERIFY (SINGLE BASH CALL)

**CRITICAL — BATCH ALL API CALLS**: To minimize permission prompts, execute Steps 3 through 6 in a **single Bash invocation**. Chain all curl commands with `&&` in one script. The script handles:
1. Create filter (or find existing)
2. Create dashboard (or find existing)
3. Create 4 gadgets
4. Configure all 4 gadgets
5. Verify and output results

### Gadget Layout (matches reference dashboard)

| Position | Gadget | statType |
|----------|--------|----------|
| Row 0, Col 0 | Pie Chart by **Assignee** | `assignees` |
| Row 0, Col 1 | Pie Chart by **Issue Type** | `issuetype` |
| Row 1, Col 0 | Pie Chart by **Status** | `statuses` |
| Row 1, Col 1 | Pie Chart by **Priority** | `priorities` |

### Batched Script Template

Run this as a **single Bash command**. Replace all `{PLACEHOLDERS}` with actual values before execution:

```bash
AUTH=$(echo -n "{EMAIL}:{API_TOKEN}" | base64 | tr -d '\n') && SITE="https://{JIRA_SITE}" && VERSION_NAME="{VERSION_NAME}" && \
echo "=== STEP 3: Create Filter ===" && \
FILTER_RESULT=$(curl -s -X POST "$SITE/rest/api/3/filter" \
  -H "Authorization: Basic $AUTH" -H "Content-Type: application/json" \
  -d "{\"name\":\"$VERSION_NAME\",\"description\":\"Issues with fixVersion or affectsVersion = $VERSION_NAME\",\"jql\":\"fixVersion = \\\"$VERSION_NAME\\\" OR affectedVersion = \\\"$VERSION_NAME\\\" ORDER BY created DESC\",\"sharePermissions\":[{\"type\":\"authenticated\"}]}") && \
FILTER_ID=$(echo "$FILTER_RESULT" | python -c "import sys,json; d=json.load(sys.stdin); print(d.get('id',''))" 2>/dev/null) && \
if [ -z "$FILTER_ID" ]; then \
  echo "Filter exists, searching..." && \
  FILTER_ID=$(curl -s "$SITE/rest/api/3/filter/search?filterName=$(echo $VERSION_NAME | sed 's/ /+/g')" \
    -H "Authorization: Basic $AUTH" | python -c "
import sys,json
data=json.load(sys.stdin)
for page_start in range(0, data.get('total',0), 50):
    for f in data.get('values',[]):
        if f['name'] == '$VERSION_NAME':
            print(f['id']); sys.exit(0)
" 2>/dev/null) && \
  if [ -z "$FILTER_ID" ]; then echo "ERROR: Could not find filter"; exit 1; fi; \
fi && \
echo "Filter ID: $FILTER_ID" && \
echo "" && \
echo "=== STEP 4: Create Dashboard ===" && \
DASH_RESULT=$(curl -s -X POST "$SITE/rest/api/3/dashboard" \
  -H "Authorization: Basic $AUTH" -H "Content-Type: application/json" \
  -d "{\"name\":\"$VERSION_NAME\",\"description\":\"Bug tracking dashboard for $VERSION_NAME\",\"sharePermissions\":[{\"type\":\"authenticated\"}],\"editPermissions\":[]}") && \
DASH_ID=$(echo "$DASH_RESULT" | python -c "import sys,json; d=json.load(sys.stdin); print(d.get('id',''))" 2>/dev/null) && \
if [ -z "$DASH_ID" ]; then echo "Dashboard may exist. Check error: $DASH_RESULT"; exit 1; fi && \
echo "Dashboard ID: $DASH_ID" && \
echo "" && \
echo "=== STEP 5: Create & Configure 4 Gadgets ===" && \
GADGET_URI="rest/gadgets/1.0/g/com.atlassian.jira.gadgets:pie-chart-gadget/gadgets/piechart-gadget.xml" && \
for STAT_CFG in "0:0:assignees:Assignee" "1:0:issuetype:Issue Type" "0:1:statuses:Status" "1:1:priorities:Priority"; do \
  COL=$(echo $STAT_CFG | cut -d: -f1) && \
  ROW=$(echo $STAT_CFG | cut -d: -f2) && \
  STAT=$(echo $STAT_CFG | cut -d: -f3) && \
  LABEL=$(echo $STAT_CFG | cut -d: -f4) && \
  G_RESULT=$(curl -s -X POST "$SITE/rest/api/3/dashboard/$DASH_ID/gadget" \
    -H "Authorization: Basic $AUTH" -H "Content-Type: application/json" \
    -d "{\"uri\":\"$GADGET_URI\",\"title\":\"Pie Chart: $VERSION_NAME\",\"color\":\"blue\",\"position\":{\"column\":$COL,\"row\":$ROW}}") && \
  G_ID=$(echo "$G_RESULT" | python -c "import sys,json; print(json.load(sys.stdin)['id'])") && \
  curl -s -X PUT "$SITE/rest/api/3/dashboard/$DASH_ID/items/$G_ID/properties/config" \
    -H "Authorization: Basic $AUTH" -H "Content-Type: application/json" \
    -d "{\"isConfigured\":\"true\",\"statType\":\"$STAT\",\"isPopup\":\"false\",\"name\":\"$VERSION_NAME\",\"refresh\":\"15\",\"projectOrFilterId\":\"\",\"id\":\"$FILTER_ID\",\"type\":\"filter\"}" -w "" && \
  echo "  $LABEL gadget created (ID: $G_ID) and configured"; \
done && \
echo "" && \
echo "=== STEP 6: Verification ===" && \
GADGET_COUNT=$(curl -s "$SITE/rest/api/3/dashboard/$DASH_ID/gadget" \
  -H "Authorization: Basic $AUTH" | python -c "import sys,json; print(len(json.load(sys.stdin).get('gadgets',[])))") && \
echo "" && \
echo "========================================" && \
echo "DASHBOARD CREATED SUCCESSFULLY" && \
echo "========================================" && \
echo "Dashboard:  $VERSION_NAME" && \
echo "URL:        $SITE/jira/dashboards/$DASH_ID" && \
echo "Filter:     $VERSION_NAME (ID: $FILTER_ID)" && \
echo "Filter JQL: fixVersion = \"$VERSION_NAME\" OR affectedVersion = \"$VERSION_NAME\" ORDER BY created DESC" && \
echo "Gadgets:    $GADGET_COUNT/4 configured" && \
echo "========================================"
```

### Key API Details

**Filter creation**: `POST /rest/api/3/filter`
- JQL: `fixVersion = "{VERSION_NAME}" OR affectedVersion = "{VERSION_NAME}" ORDER BY created DESC`
- If filter name exists → search with `GET /rest/api/3/filter/search?filterName={name}` (paginate if needed, 50 per page)

**Dashboard creation**: `POST /rest/api/3/dashboard`
- If dashboard name exists → ask user: reuse existing or create with suffix

**Gadget creation**: `POST /rest/api/3/dashboard/{id}/gadget`
- Use `uri` field (NOT `moduleKey`): `rest/gadgets/1.0/g/com.atlassian.jira.gadgets:pie-chart-gadget/gadgets/piechart-gadget.xml`

**Gadget configuration**: `PUT /rest/api/3/dashboard/{id}/items/{gadgetId}/properties/config`
- Payload must be a **flat object with ALL string values** — no nesting, no `value` wrapper
- Expect HTTP 201 for success

### Report to User
After the script completes, display:
```
DASHBOARD CREATED SUCCESSFULLY

Dashboard:  {VERSION_NAME}
URL:        https://{JIRA_SITE}/jira/dashboards/{DASHBOARD_ID}
Filter:     {VERSION_NAME} (ID: {FILTER_ID})
Filter JQL: fixVersion = "{VERSION_NAME}" OR affectedVersion = "{VERSION_NAME}" ORDER BY created DESC

Gadgets:
  1. Pie Chart by Assignee    (row 0, col 0)
  2. Pie Chart by Issue Type   (row 0, col 1)
  3. Pie Chart by Status       (row 1, col 0)
  4. Pie Chart by Priority     (row 1, col 1)
```

---

## ERROR HANDLING

### Authentication Failure (401)
- The API token may have expired
- Ask the user to generate a new token at: https://id.atlassian.com/manage-profile/security/api-tokens
- Update `Config/jira_credentials.json` with the new token

### Filter Already Exists
- Search for existing filter: `GET /rest/api/3/filter/search?filterName={FILTER_NAME}`
- If found → reuse its ID (do not create a duplicate)
- If the existing filter has a different JQL → ask the user whether to reuse or create a new one with a modified name

### Dashboard Already Exists
- Search: `GET /rest/api/3/dashboard/search?dashboardName={VERSION_NAME}`
- If found → ask the user:
  - **Reuse**: Open the existing dashboard (return URL)
  - **Create new**: Create with suffix (e.g., `{VERSION_NAME} - v2`)

### Gadget Creation Failure
- Use `uri` field (NOT `moduleKey`) when creating gadgets: `rest/gadgets/1.0/g/com.atlassian.jira.gadgets:pie-chart-gadget/gadgets/piechart-gadget.xml`
- Gadget config uses PUT to `/dashboard/{id}/items/{gadgetId}/properties/config` with a flat JSON object (all string values, no nesting)
- If gadget config fails, the gadget was created but not configured — report this to the user with the dashboard edit URL: `https://{JIRA_SITE}/jira/dashboards/{DASHBOARD_ID}/edit`

---

## REFERENCE: API ENDPOINTS SUMMARY

| Operation | Method | Endpoint |
|-----------|--------|----------|
| Create filter | POST | `/rest/api/3/filter` |
| Search filters | GET | `/rest/api/3/filter/search?filterName={name}` |
| Create dashboard | POST | `/rest/api/3/dashboard` |
| Search dashboards | GET | `/rest/api/3/dashboard/search?dashboardName={name}` |
| Add gadget | POST | `/rest/api/3/dashboard/{id}/gadget` (use `uri` field, not `moduleKey`) |
| Configure gadget | PUT | `/rest/api/3/dashboard/{id}/items/{gadgetId}/properties/config` |
| List gadgets | GET | `/rest/api/3/dashboard/{id}/gadget` |
| Get version | GET | `/rest/api/3/version/{id}` |
| Search versions | GET | `/rest/api/3/project/{key}/version?query={q}` |

---

## IMPORTANT RULES

1. **BATCH ALL CURL CALLS** into a single Bash invocation (Steps 3–6) to minimize permission prompts. The entire flow should require at most **2 Bash calls**: one to resolve the version, one to create everything.
2. **NEVER hardcode filter IDs or dashboard IDs** — always create fresh or search for existing
3. **ALWAYS use the full version name** (with project key prefix) for filter/dashboard names
4. **Filter JQL must include BOTH fixVersion and affectedVersion** using OR
5. **Share permissions**: Set to `authenticated` so all logged-in Jira users can view
6. **All 4 gadgets must be created** — if any fail, report which ones succeeded and which failed
7. **Credentials file is required** — MCP tools cannot create filters or dashboards
8. **Do NOT delete or modify existing dashboards/filters** without explicit user confirmation
