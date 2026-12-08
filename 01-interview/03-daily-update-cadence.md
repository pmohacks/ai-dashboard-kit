# Daily Update Cadence: How to Keep Your Dashboard Alive After Day 1

Most AI dashboards die on Day 3 because refreshing them feels harder than just opening your email. Pick one sustainable cadence during Step 2 so updating stays effortless.

---

## Mode A: Automatic Read-Only Sync (Personal Devices With Connectors)

**Best for:** Claude Desktop / Web / Cowork, ChatGPT, or Gemini connected to personal Gmail, Google Calendar, Notion, or a synced local folder.
- **Morning Routine (30 seconds):** Open your dashboard chat or Project and send: *"Refresh my dashboard from today's calendar, inbox since yesterday, and active tasks."*
- **Safety Rule:** Connectors stay read-only. If the dashboard suggests sending 3 follow-up emails, have the AI **draft** them for you to copy or approve manually.

## Mode B: Folder-Drop Refresh (Corporate Laptops / Spreadsheets / Jira Exports)

**Best for:** Project Managers and analysts whose company blocks OAuth/MCP connectors (`02-connectors/02-locked-down-work-laptops.md`).
- **Setup Once:** Keep one dedicated folder on your machine (for example `~/Dashboard-Inputs/` or a Project upload folder) holding 2 files max: `tasks-export.csv` and `notes-this-week.md`.
- **Morning or Monday Ritual (2 minutes):** Export fresh CSV from Jira/Asana/Sheets (remove sensitive PII/secrets first if needed), drop it into the folder, and tell your AI: *"Rebuild today's view from the updated files in my input folder."*

## Mode C: The 2-Minute Voice/Text Morning Brain Dump (Zero Connectors Needed)

**Best for:** Busy founders, ADHD workflows, Yahoo/iCloud users without native MCPs, or locked-down environments.
- **Morning Ritual (90 seconds):** Dictate or paste 6 simple lines into your dashboard chat (or optional in-dashboard Paste Refresh box using this simple grammar):
  - `Cal: 09:00 - 09:30 Standup` (today's calendar blocks)
  - `[ ] Lock Q1 budget row by 11:00` (top 3 fires or priorities)
  - `Wait: Alex - Cutover sign-off` (anyone waiting on you or owing you a reply)
- **AI Output:** Your AI immediately updates the HTML/Artifact dashboard state, highlights overdue follow-ups, and locks your Top 3 blocks for the day.

---

## Weekly Friday Reset (5 Minutes)

Regardless of Mode A, B, or C, ask your AI once a week:

> *"Archive completed items from this week, list everything still 'Waiting On' someone for >5 days, and reset the dashboard clean for Monday morning."*
