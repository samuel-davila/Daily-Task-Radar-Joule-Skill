---
name: daily-task-radar
description: >-
  Your morning to-do list, built from your inbox. Scans 3 months of email,
  filters noise, cross-checks your LMS report, and updates a live dashboard
  card with every open action item sorted by urgency. Say "update the task
  card", "run task scan", "show pending tasks", "scan emails for action
  items", or "what do I still need to do".
compatibility: >-
  Requires Joule Work Desktop with Microsoft 365 (Outlook) integration
  enabled. LMS training report (PDF) is optional but improves accuracy.
allowed-tools: search_emails list_emails get_email read_file list_mail_folders list_spaces get_space create_space add_card_to_space update_card_in_space
metadata:
  author: Samuel Davila
  version: 1.4.0
  tags: productivity email tasks spaces daily
---

# Daily Task Radar

Activate when the user says "update the task card", "run task scan", "refresh task radar", "update my tasks", "scan emails for tasks", or any similar phrase requesting an email-based task scan or task card update.

---

## Prerequisites

- **Microsoft 365 (Outlook) integration** — required. All email scanning tools depend on an active M365 connection in Joule Work Desktop. The skill will not function without it.
- **LMS training report PDF** — optional. Export from your company's Learning Management System. Must be less than 7 days old. If not provided, training-related tasks are flagged as unverified rather than excluded.

---

## Step 0 — Verify M365 Connectivity

Call `list_emails` with `folder="inbox"` and `top=1`.

- If the call succeeds: proceed to Step 1.
- If the call fails or returns an authentication or connection error: **stop immediately** and tell the user:

> "This skill requires Microsoft 365 (Outlook) to be connected in Joule Work Desktop. Go to **Settings → Connections** and enable the Microsoft 365 integration, then try again."

Do not attempt any further steps until connectivity is confirmed.

---

## Step 1 — Resolve Boss Email

Check personal instructions and conversation context for the manager's email address.

- If found, use it. Store it as BOSS_EMAIL.
- If not found, ask: **"What is your manager's email address?"** Wait for the answer before continuing.

---

## Step 1b — Discover Internal System Names

Check personal instructions and conversation context for a stored list of confirmed internal system names (SYSTEM_NAMES).

- If SYSTEM_NAMES is already available, skip the rest of this step and proceed to Step 2.
- If not found, run one lightweight discovery search:
  Call `search_emails` with `query="noreply notification automated alert system no-reply donotreply"` and `top=100`.

Extract the unique sender display names and email domain roots from the results. Also include any system names already declared in personal instructions. Deduplicate and sort alphabetically.

Present the discovered list to the user:

> "I found these automated senders in your inbox. Which should I watch for task-related emails? Reply with the numbers to keep, remove any that don't belong, and add anything I missed:
> 1. [Sender Name] ([sender@domain.com])
> 2. [Sender Name] ([sender@domain.com])
> ..."

Wait for the user's confirmation. Store the confirmed list as SYSTEM_NAMES.

**On all subsequent runs:** if SYSTEM_NAMES is in personal instructions or conversation context, skip this step entirely — do not re-run the discovery search.

---

## Step 2 — Check Training Report

Check if a training report PDF is attached to this conversation.

- If a PDF is attached and its date is 7 days old or less: store the attachment path as TRAINING_PDF and proceed to Step 3.
- If no PDF is attached, or if the PDF is older than 7 days, ask: **"Please attach your latest training completion report PDF (it should be less than a week old). You can download it from your company's Learning Management System (LMS)."**
- If the user does not provide one after asking, continue without it. In Step 7, add the note "Training report not available — training status unverified" in the Comments column of any training-related tasks.

---

## Step 3 — Resolve Focused Inbox Folder

Call `list_mail_folders` with `parentFolder="inbox"` to check if a subfolder named **"Focused"** exists.

- If found: store its folder ID as FOCUSED_FOLDER_ID.
- If not found: set FOCUSED_FOLDER_ID = `"inbox"`. Note to the user at the end of the scan (Step 9) that Focused inbox filtering was not available and the full inbox was scanned.

---

## Step 4 — Run All Email Scans in Parallel

In a **single message**, fire all 7 tool calls simultaneously. They have no dependencies on each other:

**Call A** — Emails from boss:
Call `search_emails` with `query="from:BOSS_EMAIL"` and `top=250`.

**Call B** — Deadline and urgency:
Call `search_emails` with `query="deadline due overdue past due urgent expires expiring action required reminder"` and `top=250`.

**Call C** — Training and compliance:
Call `search_emails` with `query="mandatory training compliance eLearning certification assessment badge complete by"` and `top=250`.

**Call D** — Pending actions and staffing:
Build the query by appending SYSTEM_NAMES (space-separated) to the base terms:
`query="pending waiting approval needed please provide activity recording staffing service order open activities [SYSTEM_NAMES]"` and `top=250`.

**Call E** — Performance and check-ins:
Build the query by appending SYSTEM_NAMES to the base terms:
`query="check-in progress review goal rating performance management [SYSTEM_NAMES]"` and `top=250`.

**Call F** — Inbox (most recent):
Call `list_emails` with `folder=FOCUSED_FOLDER_ID` and `top=50`. (Tool maximum is 50 — covers the most recent inbox activity.)

**Call G** — Sent items (most recent):
Call `list_emails` with `folder="sentitems"` and `top=50`.

Wait for all 7 results before continuing.

---

## Step 5 — Deep-Read Key Emails

Review the results from Step 4. For each email meeting ANY of these criteria, call `get_email` to read the full content. Batch multiple `get_email` calls in a single message:

**Do read in full:**
- Unread emails from the boss
- Emails with meeting notes, action items, or task lists in the subject or preview
- Emails with explicit deadlines or "action required" language where full context is needed
- Automated system emails from any sender in SYSTEM_NAMES that indicate a required action from the user

**Do NOT read in full:**
- Automated confirmations requiring no user action (access approvals, build pass alerts, newsletter digests, event registration confirmations)
- Emails from senders NOT in SYSTEM_NAMES that look automated and have no direct address to the user
- Emails where the preview already contains the full actionable content

**Resolution cross-check:**
While deep-reading, compare each email thread against the sent items from Call G. If the user's most recent sent reply contains resolution language — such as "resolved," "fixed," "done," "completed," "handled," "I've addressed this," "taken care of," "closed," "no longer needed," "no action needed," or any similar confirmation of completion — flag the entire thread as **RESOLVED**. Do not include RESOLVED threads in the task table in Step 7.

---

## Step 6 — Cross-Check Training Report

If TRAINING_PDF is available, call `read_file` on the PDF path.

- Any course with status "Complete" or "Substitute" in the report is resolved — exclude it from the task table even if an email still references it as pending.
- Any course referenced in email as required but absent from the report (or with a status other than Complete/Substitute) remains pending — include it.

---

## Step 7 — Build the Task Table

Compile all open/pending/waiting items into a structured table.

**Include:**
- Tasks explicitly assigned to the user by name or direct address
- Deadlines the user is personally responsible for meeting
- Items blocked waiting on someone else (⏳)
- Items partially addressed but still needing follow-up (⚠️)

**Exclude:**
- Completed, resolved, or confirmed-done items
- Threads flagged as RESOLVED in Step 5
- Automated notifications requiring no action (access approvals, build pass emails, digest newsletters, company news broadcasts)
- Emails where the user is only CC'd with no action required
- Training courses confirmed complete in the LMS report
- **Automated monitoring alerts, CI/CD pipeline notifications, infrastructure health alerts, system/application error notifications, and generic alerting emails** — unless the email explicitly names the user by their personal name as the individually responsible action owner. Being on a distribution list, a team alias, or an undirected broadcast does not qualify. If there is any ambiguity, exclude the item.

**Status rules:**
- Use **⚠️ Partially Addressed** only when there is documented partial progress AND a concrete remaining open action is still needed from the user.
- If the user's most recent reply or action indicates full resolution — even if the other party has not yet confirmed — the item must be **excluded as completed**. Awaiting external confirmation alone is not sufficient reason to keep an item open.

**Columns — in this exact order:**

| # | Requester | Date Requested/Received | Due Date | Description | Status | Comments |
|---|-----------|------------------------|----------|-------------|--------|---------|

- **#** — Sequential row number starting at 1
- **Requester** — Name and role, e.g. "Alex Johnson (Manager)", "External Contact (Customer Company)", "Ticket System (Automated)"
- **Date Requested/Received** — Date the email or notification was received (format: Mon DD, YYYY)
- **Due Date** — Explicit deadline if stated; inferred deadline if clearly implied; "N/A" if none
- **Description** — One concise sentence describing what needs to be done
- **Status** — Exactly one of: 🔴 Pending / ⚠️ Partially Addressed / ⏳ Waiting on someone else
- **Comments** — Key context: who is blocking, what was already done, what the next step is

**Sort order:** Earliest due dates first, then items with no due date sorted by status (🔴 before ⚠️ before ⏳).

---

## Step 8 — Find or Create the Space and Card

### 8a — Locate the Space

Call `list_spaces`. Look for a Space named exactly **"Daily Task Radar"**.

- If found: store its `spaceId`. Proceed to 8b.
- If not found: call `create_space` with `name="Daily Task Radar"` and `description="Open pending tasks — updated each morning via email scan."`. Store the returned `spaceId`.

### 8b — Locate the Task Card

Call `get_space` with the stored `spaceId` to read current cards.

- If one or more cards exist: store the first card's `cardId`. Proceed to 8c.
- If no cards exist: proceed to 8d.

### 8c — Update Existing Card

Call `update_card_in_space` with:
- `cardId`: the stored cardId from 8b
- `intent`: "Open pending tasks — updated [TODAY'S DATE]"
- `hint`: "table"
- `data`: the task rows from Step 7 as an array of objects with keys: #, Requester, Date Requested/Received, Due Date, Description, Status, Comments

### 8d — Create New Card

Call `add_card_to_space` with:
- `spaceId`: the stored spaceId from 8a
- `intent`: "Open pending tasks — updated [TODAY'S DATE]"
- `hint`: "table"
- `size`: "XL"
- `data`: the task rows from Step 7 as an array of objects with keys: #, Requester, Date Requested/Received, Due Date, Description, Status, Comments

---

## Step 9 — Confirm to the User

After the card is updated or created, reply with a brief summary:

- Total number of open items on the card
- Any items due within 48 hours, called out by name
- One line confirming the card was updated on the Daily Task Radar Space
- If training report was used: note how many training items were confirmed complete and excluded
- If Focused inbox subfolder was not available: note that the full inbox was scanned

Example response:
> Card updated — 14 open items. **1 urgent (due within 48 hours):** Project deadline reminder (due today EOD). Training report cross-checked — 1 item confirmed complete and excluded. Daily Task Radar Space is current.
