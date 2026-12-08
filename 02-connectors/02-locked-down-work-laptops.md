# Locked-Down Work Laptops: Zero-IT-Ticket Workflows

Using an approved AI tool at work does **not** require waiting 4 months for IT to approve OAuth plugins or third-party MCP servers. In many regulated organisations, live inbox and Jira plugins are blocked on purpose. You can still get 90% of the value safely using Tier 2 and Tier 3 patterns below.

---

## Mandatory 60-Second Compliance Check First

Before pasting ANY company data into ANY AI tool:
1. Confirm the **specific AI account/workspace** is approved by your employer's AI policy (never paste internal client data, credentials, or regulated PII into a personal free AI account).
2. Remove or mask **restricted identifiers** that are unnecessary for your dashboard (client tax IDs, bank details, salaries, health data, passwords, API keys). Replace real customer names with project codes (`Client-Alpha`) if required by NDA.

---

## 4 Workarounds That Require Zero OAuth Permissions

### 1. Redacted CSV / TSV Export (Project Trackers & Sheets)
- **Works with:** Jira, Asana, Monday.com, Smartsheet, Excel, Salesforce, ServiceNow.
- **How:** Export only the columns your dashboard needs (`Key`, `Title`, `Status`, `Owner`, `Due Date`, `Priority`, `Blocker`). Delete sensitive columns (`Description` notes with customer emails, budget unit rates) in Excel before uploading to your approved AI Project.

### 2. Calendar Snapshot (`.ics` or Text Copy)
- **Works with:** Outlook, Google Calendar, Apple Calendar.
- **How:** Switch your calendar to **Agenda / Schedule view** for the next 3 days, select and copy the text (`Ctrl+A` / `Cmd+A` on the list or `Export .ics`), or run a quick approved script locally to print just `Time | Title`. Paste those lines directly into your morning prompt.

### 3. The 60-Second Inbox Triage Summary
- **Works with:** Corporate Outlook, Yahoo, locked-down webmail.
- **How:** You do **not** need your AI reading 10,000 emails. Filter your inbox to `Flagged` or `Unread Today`, scan for only the 5 messages requiring action, and dictate 1 sentence per message into your AI chat (for example *"Sarah needs budget sign-off by 2pm; Vendor X delayed delivery to Thursday"*).

### 4. Dedicated Local Input Folder (Desktop AI Apps)
- **Works with:** Approved Claude Desktop / Cowork / Gemini / Cursor setups with local folder access.
- **How:** Point the AI strictly at **one** small subfolder (`~/Work/Dashboard-Inputs/`) rather than your whole `Documents` drive. Drop updated CSVs or meeting note `.md` files there each Monday. Never place `.env`, SSH keys, or confidential HR files anywhere inside that folder.
