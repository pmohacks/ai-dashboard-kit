# Step-by-Step Data Input & Connector Coach

Once Q4 locks the user's apps and AI plan, **never leave them guessing how to get their real data in**. Pick the matching walkthrough below and guide them strictly **one short action at a time**.

---

## Walkthrough A: Paid AI Plan With Native Connectors (Gmail, Google Calendar, Drive, Notion, Slack)

Tell the user:

> **Let's connect your accounts read-only (takes 30 seconds, zero coding):**
> 1. Click your **Profile / Settings** icon inside your AI app and open **Connectors / Integrations**.
> 2. Switch ON **Gmail (Read-only)**, **Google Calendar (Read-only)**, or **Notion (Read-only)**.
> 3. Leave **Send Email**, **Delete**, and **Edit Events** turned **OFF**.
> 4. Reply **`done`** here and I will verify what I can read before drawing your dashboard.

---

## Walkthrough B: Free `$0` AI Plan With Gmail, Google Calendar & Apple Notes (45-Second Paste)

Tell the user:

> **Zero paid subscription needed. Grab today's real inputs in 45 seconds:**
> 1. **Google Calendar:** Open Calendar, switch top-right view from Week to **Schedule**, press `Cmd+A` (or `Ctrl+A`) -> Copy, and paste those lines here.
> 2. **Gmail:** Type `is:unread is:important` in the Gmail search bar and copy just the top 3 to 5 sender + subject lines needing action.
> 3. **Apple Notes / Brain Dump:** Copy your top 3 tasks (or type 3 quick lines like `Wait: Alex - Cutover reply`).
> Paste all of that right here in one reply (you can scrub any private names first).

---

## Walkthrough C: Yahoo Mail, iCloud Mail & Apple Calendar

Tell the user:

> **Never share your Yahoo or iCloud password anywhere. Use this 60-second safe grab:**
> 1. **Yahoo / iCloud Mail:** Click **Starred** or **Flagged** for today, skim the top 3 to 5 threads requiring a human reply, and dictate or type 1 short sentence per message (for example *"Vendor X delayed delivery to Thursday"*).
> 2. **Apple Calendar:** Either read out today's meeting times OR in macOS Calendar click **File -> Export -> Export... (`.ics`)** and drop that single `.ics` file into this chat/folder.

---

## Walkthrough D: Excel, Google Sheets, Power BI, Jira, Asana & Notion Exports

Tell the user:

> **No API or IT ticket required. Drop 1 clean spreadsheet export:**
> 1. In **Google Sheets / Excel:** Click **File -> Download -> Comma Separated Values (`.csv`)**.
> 2. In **Jira / Asana / ClickUp / Monday / Power BI:** Click **Export -> CSV (Current fields)** keeping only `Key, Summary, Owner, Status, Due Date`.
> 3. In **Notion:** Open your database menu (`...`) -> **Export -> Markdown & CSV**.
> 4. Quick safety scrub: delete any column holding passwords, salaries, or private client details, then drag that single `.csv` file into this chat (or drop it into your input folder).

---

## Walkthrough E: Nervous First-Timer Dry Run (`[SAMPLE DATA]`)

Tell the user:

> **Not ready to connect or paste real info yet? Totally fine.**
> Reply **`sample`** and I will load the clean fictional files inside `05-sample-inputs/` (`sample-morning-brief.md` or `sample-project-raid.csv`) first, clearly tagged `[SAMPLE DATA]`, so you can click around V1 safely before adding any real line of your own.

---

## Mandatory 3-Line Data Verification Gate (Run Before Drawing V1)

Right after the user connects an account, uploads a CSV, pastes lines, or replies `sample`, **echo back the exact counts you received before rendering any dashboard**:

```text
Data Verified ([YOUR DATA] or [SAMPLE DATA]):
- Loaded: [X] calendar blocks, [Y] action emails/rows, [Z] priorities/waiting-on items.
- Zero invented KPIs: nothing outside these counts will be displayed as real.
Ready for Question 6 (pick your visual style)? Reply 1 or pick Style 1, 2, 3, or upload screenshots.
```
