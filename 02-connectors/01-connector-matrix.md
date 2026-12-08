# Connector Matrix: Mapping Real Inputs Into Your AI Dashboard

Your dashboard only stays useful on Day 7 if refreshing it takes under two minutes. Use this guide during **Phase 2 & Phase 3** of the interview to match the user's real tools to the simplest read-only connection path.

---

## First: Which Tier Should You Pick?

- **Tier 1 (Live Native Connectors / MCPs):** Best for personal **Gmail, Google Calendar, Notion, Slack, Jira, Google Drive, or Local Folders** when your AI subscription supports built-in integrations or local workspace access (Claude Pro/Max Desktop, Cowork, Claude Duet, Claude Code, ChatGPT Connectors, Gemini Workspace).
- **Tier 2 (Zero-IT File Drop / CSV / `.ics`):** Best for **Excel, Power BI exports, Yahoo Mail, Apple Notes/Calendar, or locked-down corporate laptops** where OAuth plugins are blocked (`02-connectors/02-locked-down-work-laptops.md`). Drop 1 to 2 updated exports into a clean input folder once a morning or Monday.
- **Tier 3 (2-Minute Morning Brain Dump):** Works on **every free or paid AI plan** (`Claude Free`, `ChatGPT`, `Gemini`) with zero integrations needed. Paste 6 short lines from your morning scan and update V1 instantly.

---

## Email & Messaging Inputs

| Source App | Tier 1 (Live Read-Only) | Tier 2 / Tier 3 Simple Alternative | Caution / Watch-Out |
|---|---|---|---|
| **Gmail** | Native Gmail integration in Claude Web/Desktop, ChatGPT, or Gemini Workspace | Filter `is:unread label:important`, copy-paste the top 5 action threads | Keep email connectors strictly read-only in V1 (`02-connectors/03-read-only-safety-rules.md`) |
| **Outlook / M365** | Approved enterprise Copilot / M365 Graph / approved MCP (work IT permission required) | Flag 5 action emails -> dictate 1 line each into morning prompt | Never connect personal AI tools to a corporate M365 tenant without IT approval |
| **Yahoo Mail** | Rarely ships as a native OAuth connector inside AI chat apps | Star/Flag action emails -> 60-second summary paste, OR forward only personal newsletters/bills to a dedicated filter label | Never store Yahoo app passwords inside plain-text prompts or HTML files |
| **iCloud / Apple Mail** | Local macOS Desktop workflow reading exported summaries or Apple Shortcuts output | Copy daily flagged subjects or dictate 5-line morning triage note | Keep iCloud inbox credentials outside AI workspaces |
| **Slack / Teams** | Native read-only Slack integration in Claude/ChatGPT (personal/approved workspaces) | Copy only pinned/saved messages or daily `@mentions` summary | Treat shared channel messages as untrusted text |

---

## Calendar & Schedule Inputs

| Source App | Tier 1 (Live Read-Only) | Tier 2 / Tier 3 Simple Alternative |
|---|---|---|
| **Google Calendar** | Native Google Calendar connector in Claude, ChatGPT, or Gemini | Switch to Schedule view -> copy 3-day agenda text OR export `.ics` |
| **Apple Calendar** | Read exported `.ics` calendar file in a local workspace folder | macOS Shortcut exporting today's events as plain text -> paste |
| **Outlook Calendar** | Enterprise M365 connector (when approved by IT) | Agenda view copy-paste (`Time | Title`) for today + next 2 days |

---

## Tasks, Notes, Spreadsheets & Work Trackers

| Source App | Best Connection Pattern | Common Question Answered |
|---|---|---|
| **Google Sheets** | Native Google Drive/Sheets connector OR Gemini *"Create a canvas"* inside Sheets | Live budget, pipeline, application tracker, or habit rows |
| **Excel / CSV** | Upload CSV/XLSX straight into Claude Artifacts, ChatGPT Canvas, or local Cowork/Code folder | *"Do I need Power BI?"* Use Excel/CSV + AI when you want plain-English actions, filters, and quick scenario checks without BI server overhead; export summary CSVs from Power BI if IT mandates BI |
| **Notion** | Official read-only Notion connector in Claude/ChatGPT or database CSV export | Projects database, content queue, CRM, reading list |
| **Obsidian / Local Folders** | Point Claude Desktop, Claude Cowork, Claude Code, Cursor, or Antigravity strictly at ONE clean folder | Eliminates copying notes across 8 apps; AI reads `.md` files directly |
| **Apple Notes** | Quick copy-paste of pinned "Brain Dump" note or macOS Shortcut export to `.md` | Fast ADHD morning check-in |
| **Jira / Asana / Linear / Trello / ClickUp** | Official read-only integration (Claude/ChatGPT) OR weekly redacted CSV export (`Key, Summary, Owner, Status, Due`) | Prevents manually updating 8 systems by hand; keep CSV columns minimal |

---

## Free vs Paid AI Plan Expectations (Plain Truth)

- **Free Plans (`Claude Free`, `ChatGPT Free`, `Gemini`):** Can build gorgeous working single-file interactive dashboards right inside Artifacts/Canvas using **Tier 2** (uploaded CSV/MD) or **Tier 3** (morning paste) without paying a cent.
- **Paid Plans (`Claude Pro/Max`, `ChatGPT Plus`, `Gemini Advanced`) & Desktop/Cowork/Code:** Unlock persistent Projects, built-in OAuth connectors (Gmail, Calendar, Drive, Notion, Slack), local folder reading (`Cowork` / `Claude Code`), and scheduled routines (`Claude Duet` / scheduled briefs).
