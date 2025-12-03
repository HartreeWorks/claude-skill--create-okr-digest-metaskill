# Skill template

Use this as the base for generating the user's OKR digest skill. Replace all `[PLACEHOLDERS]` with user-specific values.

---

## SKILL.md template

```markdown
---
name: [USERNAME]-okr-digest
description: Generate a weekly progress digest for [USER_NAME]'s OKRs. Use when [USER_NAME] asks for their "weekly digest", "OKR update", "weekly progress report", or similar. Produces a Slack-formatted message summarising progress on each objective and key result, with suggested status values and notes for the OKR spreadsheet.
---

# Weekly OKR digest

Generate a Slack message summarising progress on [USER_NAME]'s OKRs for the previous week.

## Workflow

### Step 1: Collect status from tools without integrations

[INCLUDE THIS SECTION ONLY IF USER HAS NOTION/SLACK/ASANA]

Ask [USER_NAME] to paste a status report from [TOOL]. Prompt:

> Before I gather data from your other sources, please paste a status report from [TOOL] covering the past week.

Wait for the paste before proceeding.

[IF NO SUCH TOOLS, DELETE THIS SECTION]

### Step 2: Gather data from sources

Collect evidence from these sources in parallel:

[INCLUDE RELEVANT ITEMS FROM THIS LIST:]

1. **Google Docs - Anchor documents**: Fetch these specific documents:
   - `[DOC_ID_1]` - [Description]
   - `[DOC_ID_2]` - [Description]

2. **Google Drive - Search patterns**: Search for documents matching:
   - Files with `[PATTERN]` in the filename
   - Files in folder `[FOLDER_ID]`

3. **Google Drive - Recent activity**: Search for all documents owned by [USER_NAME] modified in the last 7 days.

4. **Gmail - Sent emails**: Search sent emails from the past 7 days for evidence of work done.

5. **Gmail - Specific searches**: Search for:
   - [SPECIFIC_SEARCH_PATTERN]

6. **Google Calendar**: List events from the past 7 days. Look for [RELEVANT_EVENT_TYPES].

7. **Claude chat history**: Search past conversations for relevant activity.

8. **External outputs**: [DESCRIBE OR NOTE AS MANUAL INPUT]

### Step 3: Map evidence to key results

For each key result in `references/okr-structure.md`:
- Identify 1-5 bullet points of evidence
- Note uncertainties or ambiguous activity
- Flag explicitly if no evidence found
- Include links to sources for each claim

### Step 4: Generate the digest

Use the template in `references/slack-template.md`. Include:
- Suggested status value (Not Started / ON TRACK / AT RISK / BLOCKED / COMPLETE / DEPRIORITISED)
- Suggested status notes for column E
- Link to OKR spreadsheet: `[SPREADSHEET_URL]`

## Key principles

- **Comprehensive over concise**: Better to surface ambiguous evidence than miss things
- **Link everything**: Every claim should link to its source
- **Flag gaps explicitly**: If no evidence found for a key result, say so clearly
- **Suggest, don't assert**: [USER_NAME] makes final status decisions
```

---

## references/okr-structure.md template

```markdown
# OKR structure

## Objective 1: [OBJECTIVE_NAME]

| Key Result | Priority |
|------------|----------|
| [KR_1] | [Can't fail / Investment] |
| [KR_2] | [Can't fail / Investment] |

**Evidence signals**: [Describe what to look for - relevant docs, email patterns, calendar event types, etc.]

## Objective 2: [OBJECTIVE_NAME]

[Repeat structure]

## Quantitative tracking

For countable key results, track cumulative progress:
- [KR with numbers]: [How to find/count]
- [KR with numbers]: [How to find/count]
```

---

## references/slack-template.md template

Copy from the base template in this skill's `references/slack-template.md`, then customise:

1. Replace objective and key result placeholders with user's actual OKRs
2. Add the user's spreadsheet URL
3. Customise the "Items needing manual input" section with their specific manual-check items
4. Apply any format customisations the user requested
