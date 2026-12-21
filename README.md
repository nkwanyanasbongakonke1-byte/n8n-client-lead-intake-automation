# Client Lead Intake & AI Triage Automation (n8n v3)

An automated lead-intake and qualification system built with **n8n**, **Google Gemini**, **Google Sheets**, and **Gmail**. Every website enquiry is logged, scored for urgency, routed by priority, and prepared with a human-reviewed reply draft — so business owners respond to hot buyers first without risking unreviewed auto-replies.

[Workflow%20Example.png]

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
