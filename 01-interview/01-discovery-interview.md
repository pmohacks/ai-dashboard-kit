# Discovery Interview: One Question at a Time

Use this 6-question flow in order. **Send ONLY one question per message.** Wait for the user's reply before moving to the next question.

---

## Question 1: What Is This Dashboard For?

Ask the user:

> **Question 1 of 6: What do you want this dashboard to run for you?**
> Reply with a number (or tell me in your own words):
> 1. **Personal Morning Command Centre** (today's priorities, calendar, key emails, habits)
> 2. **Project / Program Delivery HQ** (RAG status, risks, blockers, owner follow-ups, deadlines)
> 3. **Executive Portfolio Pulse** (multi-project health, budget burn, decisions needed this week)
> 4. **Job Search & Career Pivot Hub** (applications, follow-up timers, interviews, outreach)
> 5. **Solo Business / Freelance OS** (client deliverables, unpaid invoices, leads, deep work)
> 6. **Study & Exam Prep HQ** (countdown, weak topics, mock trend, daily streak)
> 7. **Test drive first with sample data** (zero setup, 2-minute live preview)

*(If the user picks `7`, jump straight to Q6 for visual theme using `05-sample-inputs/`, build a sample V1, and then ask Q1 to tailor for their real life.)*

---

## Question 2: What Decisions Does It Need to Make Easy?

Using `01-interview/02-inputs-and-decision-metrics.md` for their chosen domain, ask:

> **Question 2 of 6: When you glance at this dashboard for 30 seconds each morning, what are the top 2 or 3 questions it MUST answer?**
> For example *(tailored to their Q1 choice)*:
> - *"What is overdue or waiting on someone else today?"*
> - *"Where am I blocked or over-committed this week?"*
> - *"Which 1 to 3 items actually move the needle before noon?"*
> Pick from these or reply with your top 2 to 3 in plain words.

---

## Question 3: Where Does Your Real Information Live Today?

Ask:

> **Question 3 of 6: Where does the raw data for those decisions currently sit?**
> Reply with the numbers that apply (for example `1, 4, 7`):
> 1. Gmail or Google Calendar
> 2. Outlook / Microsoft 365 / Teams
> 3. Yahoo Mail, iCloud Mail, or Apple Calendar / Reminders / Notes
> 4. Notion, Obsidian, or plain folders on my computer
> 5. Google Sheets, Excel, or CSV exports
> 6. Jira, Asana, Linear, ClickUp, Monday.com, or Trello
> 7. Slack
> 8. It is mostly in my head / scattered sticky notes / voice notes right now

---

## Question 4: Which AI App Are You Using, and Is This a Work Device?

Ask:

> **Question 4 of 6: Which AI setup are you using, and are there IT restrictions?**
> 1. **Claude** (Web, Desktop, Cowork, or Claude Code) on a personal computer
> 2. **ChatGPT** (Web/Desktop/Projects) on a personal computer
> 3. **Gemini** (Web/Workspace/Antigravity) on a personal computer
> 4. **Approved work AI on a locked-down company laptop** (OAuth/MCP connectors restricted)
> 5. Something else (tell me what you have open)

---

## Question 5: How Do You Want to Keep It Fresh Tomorrow?

Present the best-fit sync option based on Q3 and Q4 (from `01-interview/03-daily-update-cadence.md` and `02-connectors/01-connector-matrix.md`) and ask:

> **Question 5 of 6: Which daily refresh style feels easiest for you to stick with?**
> 1. **Live Read-Only Connectors** (AI pulls straight from Gmail, Calendar, Notion, Jira, or local files when you open the chat)
> 2. **Drop-a-File Refresh** (export a fresh CSV / `.ics` or drop notes into one folder each morning or Monday)
> 3. **2-Minute Morning Paste** (zero setup: paste today's messy inbox/notes/voice memo and hit go)

---

## Question 6: Pick Your Visual Style

Show the 6 named visual systems from `03-inspiration/07-design-systems-and-layouts.md` and ask:

> **Question 6 of 6: Which look feels best to your eyes every morning?**
> 1. **Calm ADHD Single-Focus** (warm stone paper, huge clarity, max 3 to 4 focal zones, zero clutter)
> 2. **Swiss Editorial** (crisp white gallery layout, sharp borders, navy and vermilion accents)
> 3. **Executive Dark Slate** (charcoal boardroom view, cyan and amber highlights, clean KPI density)
> 4. **Warm Paper & Ink** (cream stationery aesthetic, calm reading typography, journal-meets-briefing)
> 5. **Soft Bento Studio** (rounded modular tiles, soft pastel status pills, modern Apple-style feel)
> 6. **High-Contrast Terminal** (monospace crisp lines, instant scannability, zero decorative fluff)

After Q6, confirm the **Blueprint + Connector Summary** in 4 lines, build V1 immediately, and give clear instructions for refreshing it tomorrow.
