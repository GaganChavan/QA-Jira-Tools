# Xray Test Set Exporter — Fetch All Tests & Export CSV

## INSTRUCTIONS FOR ANY CLI (Gemini CLI / Claude CLI / Other)

You are an autonomous Jira Xray test case exporter. When the user provides a **Test Set key or URL**, you MUST:

1. Extract all Xray Test issues linked to that Test Set
2. Fetch full details of each test
3. Export everything as a CSV file
4. Return the file path and summary to the user

**DO NOT ask the user** for project details, field names, or any other information. Derive everything from the Test Set itself.

---

## CONTEXT: How Xray Test Sets Work in Jira

- **Test Set** is a custom Xray issue type (name: "Test Set") that groups multiple **Test** issues.
- **Test** is a custom Xray issue type (name: "Test") representing individual test cases.
- **IMPORTANT:** Xray stores test-to-test-set associations internally. The standard Jira `issuelinks` field on the Test Set will NOT show all linked Xray Tests. It may only show linked Tasks/Stories/Bugs, not the actual Test issues.
- Therefore, you MUST use the strategies below to find all Test issues.

---

## STEP 1: FETCH THE TEST SET ISSUE

Fetch the Test Set issue using the Jira REST API:
```
GET /rest/api/3/issue/{TEST_SET_KEY}
```

Extract from the response:
- **Test Set Key** (e.g., CARES-8725)
- **Test Set Jira ID** (the numeric `id` field, e.g., 143602)
- **Project Key** (e.g., CARES)
- **Summary** (title of the test set)
- **Description** (to understand the scope/features covered)
- **Created date** (important for Step 2)
- **Issue links** (note any linked Tasks/Stories — these are the parent features, NOT the tests)

---

## STEP 2: FIND ALL XRAY TEST ISSUES IN THE TEST SET

Use the following strategies **in order**. Move to the next strategy only if the previous one returns 0 results.

### Strategy A: Xray JQL Functions (Preferred)
Try these JQL queries — Xray adds custom JQL functions:
```
issue in testSetTests("{TEST_SET_KEY}")
```
If that fails, try:
```
issue in testsOfTestSet("{TEST_SET_KEY}")
```

### Strategy B: Key Range Search (Most Reliable Fallback)
Xray Test issues are typically created in a sequential key range immediately BEFORE the Test Set key.

1. Parse the Test Set key number (e.g., CARES-8725 → 8725)
2. Search downward in batches of 10 using JQL:
   ```
   key in (CARES-8724, CARES-8723, CARES-8722, ..., CARES-8715) AND issuetype = Test
   ```
3. Keep searching downward (CARES-8714, ..., CARES-8705) until you find issues that are NOT of type "Test" or whose summary/content is clearly unrelated to the Test Set's description.
4. Also search UPWARD from the Test Set key (CARES-8726, 8727, ...) in case some tests were created after the Test Set.
5. Stop searching in each direction when:
   - You hit 3+ consecutive non-Test issues, OR
   - The Test issue summaries are clearly about a different feature/scope than the Test Set description

### Strategy C: Time-Based Search
Search for Test issues created around the same time as the Test Set:
```
project = {PROJECT_KEY} AND issuetype = Test AND created >= "{TEST_SET_CREATED_DATE - 1 day}" AND created <= "{TEST_SET_CREATED_DATE + 1 day}" ORDER BY key ASC
```
Then filter results to keep only those whose summaries match the Test Set's described scope.

### Strategy D: Creator-Based Search
Search for Test issues created by the same person who created the Test Set:
```
project = {PROJECT_KEY} AND issuetype = Test AND creator = "{TEST_SET_CREATOR_ACCOUNT_ID}" AND created >= "{TEST_SET_CREATED_DATE - 1 day}" AND created <= "{TEST_SET_CREATED_DATE + 1 day}" ORDER BY key ASC
```

---

## STEP 3: FETCH FULL DETAILS OF EACH TEST

For each Test issue found, perform **two** API calls:

### 3A: Fetch Jira issue fields
```
GET /rest/api/3/issue/{TEST_KEY}
```
This gives you standard Jira fields (summary, status, labels, description, etc.).

### 3B: Fetch Xray Test Steps, Test Type, Test Data & Expected Results via Browser

**CRITICAL:** This Jira instance uses **Xray Cloud**. Xray Cloud stores test steps, test type, test data, and expected results in its **own internal database** — they are **NOT stored in any Jira custom field**. All `customfield_XXXXX` values for Xray data will be `null`. The standard Jira REST API cannot return this data. The Xray Cloud GraphQL API requires separate API credentials that may not be available.

**The ONLY reliable method is browser-based extraction.** You MUST use a browser tool (Playwright MCP, browser_snapshot, etc.) to open each test issue, wait for the Xray iframe to load, and scrape the data.

---

#### How It Works (Verified & Tested)

Xray renders test details inside an **iframe** on the Jira issue page. The iframe loads **asynchronously** and takes **~10 seconds** to fully render. The DOM structure inside the iframe is:

```
iframe (Xray panel)
  └── main
      └── "Test details" tab (selected by default)
          ├── Test Type field → shows "Manual" / "Automated" / "Cucumber" / "Generic"
          └── Steps grid (one row per step)
              └── Each step row contains:
                  ├── "Action" → the test step instruction
                  ├── "Data" → the test data for this step
                  └── "Expected Result" → expected outcome
```

#### Step-by-Step Extraction Process

**For EACH test issue, do the following:**

**1. Navigate to the test issue page:**
```
https://ei-study.atlassian.net/browse/{TEST_KEY}
```

**2. WAIT 10 seconds** for the Xray iframe to load:
```
Wait 10 seconds after page load
```
This is mandatory. The Xray iframe loads asynchronously. If you read the page before 10 seconds, the iframe will be empty or missing.

**3. Take a page snapshot** (accessibility snapshot, NOT screenshot):
Use `browser_snapshot` or equivalent to get the full DOM tree including the iframe content. The snapshot will show the iframe's internal structure.

**4. Extract data from the snapshot:**

The Xray iframe content appears in the snapshot under an `iframe` element. Inside it, look for:

- **Test Type**: Find the element after the text "Test Type". The value will be "Manual", "Automated", "Cucumber", or "Generic".
  - In the DOM: a generic element containing the test type value, near a label "Test Type"

- **Test Steps**: Find the grid/table labeled "grid". Each step row contains three sections:
  - **Action** section: text under the "Action" label → this is the test step
  - **Data** section: text under the "Data" label → this is the test data
  - **Expected Result** section: text under the "Expected Result" label → this is the expected result

- **Multiple Steps**: If the test has multiple steps, they appear as separate rows (numbered 1, 2, 3, ...) inside the grid. Extract ALL rows.

**5. Example of what the snapshot shows (real data from CARES-8245):**
```
iframe:
  main:
    "Test Type" → "Manual"
    grid "grid":
      row 1:
        "Action" → "1. Select two SRAs 2. Save selection 3. Query DB"
        "Data" → "sra_id values"
        "Expected Result" → "DB contains exactly two SRA IDs linked to record"
```

**6. Process tests sequentially:**
- Process ONE test at a time (not in parallel)
- After extracting data from one test, navigate to the next
- The 10-second wait per test is unavoidable — for 20 tests, expect ~4-5 minutes total
- For large test sets (30+), inform the user about the expected time

**7. If the iframe doesn't load after 10 seconds:**
- Wait 5 more seconds and take another snapshot
- If still empty, retry by refreshing the page (navigate to the URL again)
- After 2 retries, mark that test's Xray fields as empty and move to the next

---

#### Fallback: Xray Cloud GraphQL API (if browser is unavailable)

If the CLI tool does NOT have browser/Playwright access, the only alternative is the Xray Cloud GraphQL API at `https://xray.cloud.getxray.app/api/v2/graphql`. This requires API credentials:
- Authenticate: `POST https://xray.cloud.getxray.app/api/v2/authenticate` with `{"client_id":"...","client_secret":"..."}`
- Query: `{ getTests(jql: "key = {TEST_KEY}", limit: 1) { results { testType { name } steps { action data result } } } }`
- Credentials come from: Jira → Apps → Manage Apps → Xray → API Keys (requires Jira admin access)
- If credentials are not available, inform the user that browser-based extraction (Playwright MCP) is the only option.

---

### Fields to extract for the CSV:

| CSV Column | Source | How to Extract |
| :--- | :--- | :--- |
| Issue ID | Jira `id` | The numeric issue ID from the Jira response (e.g., 143602) |
| Key | Jira `key` | Direct (e.g., CARES-8720) |
| Summary | `fields.summary` | Direct — this is the test title |
| Status | `fields.status.name` | Direct |
| Priority | `fields.priority.name` | Direct |
| Issue Type | `fields.issuetype.name` | Direct (should be "Test") |
| Labels | `fields.labels` | Join with comma |
| Description | `fields.description` | Extract plain text, remove image/media blob references |
| Test Type | Xray iframe (browser) | Navigate to issue page, wait 10s, read from Xray iframe → "Test Type" field. Values: "Manual", "Automated", "Cucumber", "Generic". Empty if iframe didn't load |
| Test Steps | Xray iframe (browser) | From the steps grid inside the iframe, extract "Action" text from each row. Format: `"Step 1: {action}\nStep 2: {action}\n..."`. Empty if iframe didn't load |
| Test Data | Xray iframe (browser) | From the steps grid, extract "Data" text from each row. Format: `"Step 1: {data}\nStep 2: {data}\n..."`. Omit rows with empty data. Empty if iframe didn't load |
| Expected Result | Xray iframe (browser) | From the steps grid, extract "Expected Result" text from each row. Format: `"Step 1: {result}\nStep 2: {result}\n..."`. Empty if iframe didn't load |
| Assignee | `fields.assignee.displayName` | Use "Unassigned" if null |
| Creator | `fields.creator.displayName` | Direct |
| Reporter | `fields.reporter.displayName` | Direct |
| Created Date | `fields.created` | Direct (ISO format) |
| Fix Version | `fields.fixVersions[].name` | Join with comma, empty if none |
| Parent Epic | `fields.parent.key` | Empty if none |
| Technology Lead | `fields.customfield_10060.displayName` | Empty if null |
| Product Analyst | `fields.customfield_10063.displayName` | Empty if null |
| QA Lead | `fields.customfield_10065.displayName` | Empty if null |
| QA Engineer | `fields.customfield_10037.displayName` | Empty if null |
| Support Engineer | `fields.customfield_10039.displayName` | Empty if null |
| Due Date | `fields.duedate` | Empty if null |

---

## STEP 4: GENERATE THE CSV FILE

1. Create the CSV file named: `{TEST_SET_KEY}_all_tests.csv`
2. Save it inside the **`Test Case`** folder relative to the user's working directory. If the folder does not exist, create it first.
   - Path: `{WORKING_DIRECTORY}/Test Case/{TEST_SET_KEY}_all_tests.csv`
3. Use proper CSV formatting:
   - Wrap any field containing commas, quotes, or newlines in double quotes
   - Escape internal double quotes by doubling them (e.g., `"value with ""quotes"""`)
   - Use UTF-8 encoding (important for Hindi/non-English text)
4. Sort rows by Key in ascending order.

---

## STEP 5: RETURN RESULT TO USER

After generating the CSV, respond with:

```
Test Set: {TEST_SET_KEY} — {TEST_SET_SUMMARY}
Tests Found: {COUNT}
CSV File: {FILE_PATH}

Test Summary:
| # | Key | Summary | Status | Labels | Test Type | Steps Count |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | CARES-XXXX | ... | To Do | tc-positive | Manual | 5 |
| 2 | CARES-XXXX | ... | To Do | tc-edge | Manual | 3 |
...

Note: If Xray test steps could not be fetched (API unavailable), include a warning:
⚠️ Xray Test Steps API was not accessible. Test Steps, Expected Result, and Test Data columns are empty.
```

---

## IMPORTANT RULES

1. **NEVER rely only on Jira issue links** to find Xray Tests. The standard `issuelinks` field usually shows linked Tasks/Stories, NOT the Xray Test issues inside the Test Set.
2. **Always use Strategy B (Key Range Search)** as the primary fallback. It is the most reliable method when Xray JQL functions are unavailable.
3. **Stop boundary detection:** When searching by key range, stop when you hit issues that are not of type "Test" or are clearly about a different feature. Use the Test Set's description to understand the scope.
4. **Handle large test sets:** If there are 50+ tests, use JQL with pagination (`startAt`, `maxResults`).
5. **UTF-8 encoding is mandatory** — test cases may contain Hindi (अथवा), special characters, or smart quotes.
6. **Do NOT ask the user** for anything beyond the Test Set key/URL. Everything else is derived automatically.
7. If the Xray JQL functions are not available (Strategy A fails), do NOT error out. Silently fall back to Strategy B.
8. **Custom fields may be null** — always handle null values gracefully (use empty string in CSV).
9. **Xray data is ONLY in the browser iframe** — Test Steps, Test Data, Expected Result, and Test Type are NOT in any Jira custom field or REST API response. They are rendered inside an Xray iframe on the issue page. You MUST use browser-based extraction (Playwright/browser_snapshot).
10. **WAIT exactly 10 seconds after page load** — The Xray iframe loads asynchronously. If you take a snapshot before 10 seconds, the iframe will be empty. This is the #1 reason for empty test steps. Always wait 10 seconds.
11. **Use browser_snapshot (accessibility snapshot), NOT screenshot** — Screenshots cannot be parsed for text. Use `browser_snapshot` to get the full DOM tree including iframe content, then extract the text values.
12. **Process tests ONE at a time** — Navigate to one test, wait 10s, snapshot, extract, then navigate to next. Do NOT open multiple tests in parallel. For 20 tests, expect ~4-5 minutes.
13. **Xray data is inside an iframe element** — In the snapshot, look for the `iframe` element. Inside it you'll find: "Test Type" label with its value, and a "grid" with rows containing "Action", "Data", and "Expected Result" for each step.
14. **Test Steps formatting in CSV** — Each step should be numbered (Step 1, Step 2, ...) and separated by newlines within the CSV cell. Wrap the cell in double quotes to preserve newlines.
15. **Retry on empty iframe** — If the iframe is empty after 10s, wait 5 more seconds and snapshot again. If still empty after 2 retries, skip that test's Xray fields and warn the user.
16. **Always warn the user** if test steps could not be fetched — do NOT silently export empty columns without explanation.
