# AI Meeting-to-Execution Workflow (n8n)

Turns a raw meeting transcript into structured, tracked tasks - using AI agents to understand the meeting and deterministic logic to validate, route, store, and notify.

## Problem Statement

- **User:** teams and students who attend meetings and need to act on what was discussed.
- **Pain point:** after a meeting, action items get forgotten, owners are unclear, deadlines slip, and blockers go untracked.
- **Goal:** automatically convert an unstructured meeting transcript into structured, assigned, and tracked tasks - with validation, human review for unclear items, and daily reminders.
- **Expected output:** a row per task in Google Sheets (owner, task, priority, deadline, sentiment, status), an assignment email to each owner, a review email for any unclear task, and a daily reminder email for incomplete tasks.

## Workflow Explanation

```
Form → AI Agents → Validation → Routing → Store / Notify / Review
```

**Workflow 1 - Meeting-to-Execution** (form-triggered):

*Major steps and AI nodes:*
1. **Form Trigger** (deterministic) – collects meeting title + transcript
2. **Edit Fields** (deterministic) – normalizes the input
3. **Sentiment Agent** (AI) – detects meeting tone & urgency
4. **Summarizer Agent** (AI) – summary, decisions, blockers
5. **Task Extractor Agent** (AI) – pulls out tasks (owner, task, deadline, confidence)
6. **Split Out** (deterministic) – one item per task
7. **Priority Classifier Agent** (AI) – High / Medium / Low per task

*Deterministic nodes and branches:*
8. **Validation Layer** (Code) – merges the data and applies rules to flag problems
9. **Needs Review?** (IF) – the branch point that routes each task:
   - **valid** → **Store Tasks** (Google Sheets) → **email to owner**
   - **needs review** (missing owner/deadline or low confidence) → **Human Review email**

*Final output:* tasks stored in Google Sheets, assignment emails sent to owners, and review emails for unclear tasks.

**Workflow 2 - Daily-Reminder** (Schedule/Cron trigger, runs daily):
1. **Read Tasks** (Google Sheets) – read all stored tasks
2. **Only Pending** (Filter, deterministic) – drop tasks marked Completed
3. **Send Reminder** (Gmail) – email a reminder for each incomplete task

## AI vs Deterministic

| AI does the reasoning | Code does the control |
|---|---|
| Summarize, extract tasks, classify priority, detect sentiment | Validation, routing, storage, notifications, reminders |

The AI never decides where data goes - it only produces structured JSON. The deterministic nodes act on it.

## Validation rules

A task is sent to **human review** if: owner missing, deadline missing, or confidence < 0.7.
A task is flagged **urgent** if priority is High, and **attention** if sentiment is Negative/Stressful.

## Setup

1. Import `Meeting-to-Execution.json` and `Daily-Reminder.json` into n8n.
2. Add credentials: OpenAI (or n8n free credits), Google Sheets, Gmail.
3. Create a Google Sheet `Meeting Tasks` with headers: `Meeting, Owner, Task, Priority, Deadline, Sentiment, Status, Urgent`.
4. Set your email in the Gmail nodes.
5. Open the form, paste a transcript (see `sample-input.json`), submit.

## Files

- `Meeting-to-Execution.json` – main workflow
- `Daily-Reminder.json` – reminder workflow
- `sample-input.json` / `sample-output.json` – example input and output
- `LOOM_SCRIPT.md` – video walkthrough script
