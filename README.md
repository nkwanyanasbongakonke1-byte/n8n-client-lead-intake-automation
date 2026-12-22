# Client Lead Intake & AI Triage Automation (n8n v3)

An automated lead-intake and qualification system built with **n8n**, **Google Gemini**, **Google Sheets**, and **Gmail**. Every website enquiry is logged, scored for urgency, routed by priority, and prepared with a human-reviewed reply draft — so business owners respond to hot buyers first without risking unreviewed auto-replies.

<img src="Workflow%20Example.png" alt="n8n v3 Workflow" width="100%">

## What It Does

1. **Captures Enquiries (`On form submission`):** Collects Full Name, Email, Phone, Service Needed, and an optional **Project Details** box so leads can share urgency, scope, and budget.
2. **Normalizes Data (`Edit Fields`):** Standardizes fields and stamps each submission with `submittedAt` and `status: new`.
3. **Scores Lead Intent (`Basic LLM Chain` + Google Gemini):** Evaluates each enquiry using clear business rules:
   - **`HOT`:** Urgent timeline (this week/ASAP), clear project scope, or stated budget.
   - **`WARM`:** Specific service requested with valid contact details, but no urgency or budget mentioned.
   - **`LOW`:** Vague general enquiry, missing details, or test/spam message.
4. **Parses & Validates (`Code in JavaScript`):** Converts the AI output into clean structured fields (`priority`, `reason`, `draft_reply`, `is_valid_email`, `needs_urgent_alert`).
5. **Logs to CRM (`Append row in sheet`):** Appends every lead cleanly to Google Sheets for tracking and reporting.
6. **Routes by Priority (`If` — `priority == HOT`):**
   - **`HOT` (`true` branch):** Sends an **`[URGENT HOT LEAD]`** alert email (`Send a message`) and automatically creates a ready-to-review **Gmail Draft** (`Create a draft`) addressed to the lead — **never auto-sent**.
   - **`WARM` / `LOW` (`false` branch):** Sends a standard non-urgent summary email (`Send a message1`) so the inbox stays focused on high-intent buyers.

## Sample Urgent Lead Alert

```text
Subject: [URGENT HOT LEAD] Thabo Dlamini - workflow automation

AI Priority: HOT
Why: The lead has an urgent timeline for this week, a specific project scope, and a stated budget.

Suggested Reply:
Thank you for reaching out regarding your urgent WhatsApp and invoice automation project. A member of our team will contact you shortly to discuss your requirements and project timeline.
```

## Tech Stack

- **Automation:** n8n Cloud
- **AI Triage:** Google Gemini (`Basic LLM Chain` + custom JavaScript parser)
- **CRM Logging:** Google Sheets
- **Alerts & Drafts:** Gmail API

## Files in This Repository

- `Client Lead Intake & Instant Alert.json` — Exported n8n v3 workflow (import directly into n8n and reconnect your Google Sheets & Gmail credentials)
- `Workflow Example.png` — Full n8n v3 canvas screenshot
- `Client Leads Tracker.png` — Google Sheets CRM tracker view

## How to Import

1. Download `Client Lead Intake & Instant Alert.json`.
2. In n8n, open a new workflow → click **`...`** → **Import from File**.
3. Reconnect your **Google Sheets**, **Gmail**, and **Google Gemini** credentials, then update the alert recipient email.
4. Submit a test enquiry to verify both the `HOT` and `WARM`/`LOW` branches.
