---
name: create-okr-digest-skill
description: Guide users through creating their own personalised weekly OKR digest skill. Use when someone asks to "create an OKR digest skill", "make a weekly progress report skill", "set up OKR reporting", or similar. Walks through gathering OKRs, data sources, and preferences, then generates a packaged skill.
---

# Create OKR digest skill

Guide a user through creating a personalised skill that generates weekly OKR progress digests.

## Workflow overview

This process takes ~10 minutes across 4 phases:

1. **Setup** (~1 min): Calibrate experience level, explain the process
2. **Gather OKRs** (~3 min): Collect their objectives and key results
3. **Gather data sources** (~4 min): Identify where evidence of progress lives
4. **Review & generate** (~2 min): Show the output format, take customisation requests, generate the skill

## Phase 1: Setup

### 1.1 Calibrate experience

Ask:

> Have you created a Claude Skill before?

If **yes**: Be concise, skip explanations of what skills are.

If **no**: Briefly explain:

> A Claude Skill is a set of instructions that teaches Claude how to do a specific task for you. Once we create your OKR digest skill, you'll be able to start a new chat, say "give me my weekly digest", and Claude will search your docs, emails, and calendar to compile a progress report.

### 1.2 Orient the user

Explain:

> Here's what we'll do:
> 
> 1. **Gather your OKRs** – You'll share your objectives and key results
> 2. **Identify your data sources** – Where does evidence of your work live? (Google Docs, Gmail, Calendar, etc.)
> 3. **Review the output format** – I'll show you what the weekly digest will look like
> 4. **Generate your skill** – I'll package it for you to save
>
> This takes about 10 minutes. Ready?

Wait for confirmation before proceeding.

## Phase 2: Gather OKRs

Ask:

> Please share your OKRs. You can:
> - Paste a link to your OKR spreadsheet
> - Paste the content directly
> - Upload a screenshot
>
> I need to see your objectives, key results, and their priorities (Can't fail / Investment).

Once received, parse into this structure:

```
Objective 1: [Name]
- KR: [Key result] | Priority: [Can't fail / Investment]
- KR: [Key result] | Priority: [Can't fail / Investment]

Objective 2: [Name]
...
```

Confirm with the user:

> Here's what I understood. Is this correct?
> [Display parsed OKRs]

Also ask:

> What's the link to your OKR spreadsheet? (This will appear in the digest so you can click through to update it.)

## Phase 3: Gather data sources

### 3.1 Tools inventory

Ask:

> Which of these tools do you use for work? (I'll search these for evidence of progress)
> 
> - Google Drive / Docs
> - Gmail
> - Google Calendar
> - Notion
> - Slack
> - Asana
> - Other (please specify)

Note: Claude currently has integrations for Google Drive, Gmail, and Calendar. For Notion/Slack/Asana, the skill will prompt the user to paste a status report.

### 3.2 Anchor documents

Ask:

> Are there specific documents you update regularly that I should always check? For example:
> - A weekly planning doc
> - Project status documents
> - A work log or journal
>
> Please share links to any "anchor documents" you'd like me to review each week.

### 3.3 Search patterns

Ask:

> Do you use any naming conventions that would help me find relevant documents? For example:
> - Documents with "[Project]" in the title
> - Files in a specific folder
> - A particular tag or label

### 3.4 External outputs

Review the user's OKRs for any that involve publishing, shipping, or external outputs. If relevant, ask:

> Some of your key results involve [publishing posts / sending newsletters / shipping features / etc.]. Is there a URL or data source where I can check progress on these?
>
> For example:
> - A blog or publication URL
> - A Substack dashboard
> - A product changelog
>
> If this data isn't accessible online, I'll add it to the "manual input" section of your digest.

### 3.5 Summarise data sources

Confirm:

> Here's how I'll gather evidence for your digest:
>
> **Automated sources:**
> - [List Google Drive searches, Gmail searches, Calendar queries]
> - [List anchor documents]
>
> **Manual input required:**
> - [List anything that needs manual checking]
>
> Does this look right?

## Phase 4: Review & generate

### 4.1 Show the output format

Show the user an example digest using their actual OKRs (see `references/slack-template.md` for the template structure). Explain:

> Here's what your weekly digest will look like. It's formatted for Slack but also works in other contexts.
>
> [Show example with their objectives and key results]
>
> Key features:
> - Each key result gets 1-5 bullet points of evidence with links
> - Suggested status value (ON TRACK / AT RISK / etc.)
> - Copy-pasteable status notes for your spreadsheet
> - A "manual input" section for anything I couldn't find automatically

### 4.2 Customisation

Ask:

> Would you like to customise anything about this format?
> - Add or remove sections
> - Change how status suggestions are formatted
> - Add specific questions you want answered each week
> - Other preferences

Incorporate any requested changes.

### 4.3 Generate the skill

Create three files:

1. **SKILL.md** – Main workflow (use `references/skill-template.md` as the base)
2. **references/okr-structure.md** – Their parsed OKRs and evidence signals
3. **references/slack-template.md** – The output template (customised if requested)

Package the skill:

```bash
python3 /mnt/skills/examples/skill-creator/scripts/package_skill.py /home/claude/[username]-okr-digest /mnt/user-data/outputs
```

Deliver with:

> Your OKR digest skill is ready!
>
> [Download link]
>
> **To use it:**
> 1. Click "Save skill" to add it to your Claude account
> 2. Start a new conversation
> 3. Say "give me my weekly digest" (or similar)
>
> **Tip:** Set a weekly Slack reminder linking to Claude to prompt yourself each Monday.

## Key principles for generated skills

- **Comprehensive over concise**: Surface ambiguous evidence rather than missing things
- **Link everything**: Every claim should link to its source
- **Flag gaps explicitly**: If no evidence found for a key result, say so clearly
- **Suggest, don't assert**: User makes final status decisions
- **Manual input is fine**: Some data sources can't be automated; prompt for manual input instead
