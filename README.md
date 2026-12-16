# Client Lead Intake & Instant Alert (n8n)

An end-to-end **n8n** workflow that captures consultation enquiries from a public intake form, cleans and standardizes every field, logs each lead into a **Google Sheets** CRM tracker, and sends an instant **Gmail** alert so teams can respond within minutes.

<img src="./Client%20Leads%20Tracker.png" alt="n8n Client Lead Intake Workflow" width="100%" />

## How It Works

1. **n8n Form Trigger (`On form submission`)** — Collects `Full Name`, `Email`, `Phone`, and `Service Needed` (`Data Dashboard`, `Workflow Automation`, `General Enquiry`).
2. **Data Normalization (`Edit Fields`)** — Trims whitespace, lowercases email/service values, stamps `status = new`, and preserves `submittedAt`.
3. **CRM Logging (`Google Sheets`)** — Appends each cleaned lead as a new row in `Client Leads Tracker`.
4. **Instant Notification (`Gmail`)** — Sends a formatted lead summary email immediately upon submission.

## Files Included

- [`Client Lead Intake & Instant Alert.json`](Client%20Lead%20Intake%20%26%20Instant%20Alert.json) — Exported n8n workflow blueprint (ready to import into n8n Cloud or self-hosted n8n).
- [`Client Leads Tracker.png`](<img src="./Client%20Leads%20Tracker.png" alt="n8n Client Lead Intake Workflow" width="100%" />) — Verified 4-node execution screenshot.

## Tech Stack

- **n8n** (Form Trigger, Set/Edit Fields, Google Sheets, Gmail)
- **Google Workspace** (Google Sheets, Gmail OAuth2)
