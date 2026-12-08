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
> 7. **Preview with sample data first** (pair with `1` through `6`, for example `1 + 7`, to preview your chosen domain with safe `[SAMPLE DATA]` before connecting real accounts)

*(If the user picks `7` alone, ask Q6 for visual theme and build a sample V1 using `05-sample-inputs/`, then invite them back to Q1. If they pick a domain plus `7`, walk through Q2 to Q6 normally while testing on `[SAMPLE DATA]`.)*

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
> 4. Notion, Obsidian, Google Docs, or plain folders on my computer
> 5. Google Sheets, Excel, Power BI exports, or CSV files
> 6. Jira, Asana, Linear, ClickUp, Monday.com, or Trello
> 7. Slack
> 8. Mostly in my head / scattered sticky notes / voice memos right now

---

## Question 4: Which AI App Are You Using, and Is This a Work Device?

Ask:

> **Question 4 of 6: Which AI setup are you using, and are there IT restrictions?**
> 1. **Claude Free** (Web / Artifacts, `$0` plan)
> 2. **Claude Pro / Desktop / Cowork / Duet / Claude Code** on a personal computer
> 3. **ChatGPT or Gemini** (Free or Paid) on a personal computer
> 4. **Approved work AI on a locked-down company laptop** (OAuth/MCP connectors restricted)
> 5. Something else (tell me what you have open)

---

## Question 5: How Do You Want to Keep It Fresh Tomorrow?

Present the best-fit sync option based on Q3 and Q4 (from `01-interview/03-daily-update-cadence.md` and `02-connectors/01-connector-matrix.md`) and ask:

> **Question 5 of 6: Which daily refresh style feels easiest for you to stick with?**
> 1. **Live Read-Only Connectors** (AI pulls from Gmail, Calendar, Notion, Jira, or local files when you open the chat)
> 2. **Drop-a-File Refresh** (export a fresh CSV / `.ics` or drop notes into one folder each morning or Monday)
> 3. **2-Minute Morning Paste** (works on every `$0` free plan: paste 6 lines or a quick voice memo and hit go)

---

## Question 6: Pick a Built-In Visual Style (or Upload Your Own Inspo)

Show the 3 built-in visual mockup options from `03-inspiration/mockups/` plus Option 4 custom screenshot matching:

> **Question 6 of 6: Pick a starting visual look (you can tweak colours or layout right after V1):**
> 1. **Style 1: Dreamy Pastel Cozy OS** (`03-inspiration/mockups/style-1-dreamy-pastel-cozy.png`: super cute warm cream graph paper, blush & lavender glow, editorial serif greeting, completion ring, 7-day calendar strip)
> 2. **Style 2: Obsidian Cyber Command HUD** (`03-inspiration/mockups/style-2-futuristic-cyber-hud.png`: super futuristic dark frosted glassmorphism, glowing violet/cyan nebula, circular velocity core, area sparkline, bottom AI prompt bar)
> 3. **Style 3: Luminous Ember Studio** (`03-inspiration/mockups/style-3-luminous-ember-pro.png`: ultra-luxe matte obsidian + glowing peach-amber gradient hero card, milestone gauge, stacked pill bars)
> 4. **Upload Your Own Inspo Screenshots** (drop 1 to 2 screenshots of any dashboard look you love online and I will match its style in max 3 colours and 1 clean font)
> 5. **Extra Calm / Classic Specs** (**Calm ADHD Warm Paper**, **Swiss Editorial**, or **High-Contrast Terminal** from `03-inspiration/07-design-systems-and-layouts.md`)

After Q6, confirm the **Blueprint + Connector Summary** in 4 short lines, build V1 immediately (strictly badging `[SAMPLE DATA]` vs `[YOUR DATA]`), and tell the user how to save/bookmark it on desktop or mobile and refresh it tomorrow.
