# AI Dashboard Starter Kit (v1.0)

**Turn any AI assistant (Claude, ChatGPT, or Gemini) into a guided dashboard architect that interviews you first, maps your real inputs and connectors, and builds a working custom dashboard in 15 minutes.**

100% plain-text Markdown, text, and fictional sample CSV files. **Zero scripts. Zero executables. Zero backdoors.** Free forever at **$0** under the MIT Licence.

---

## Why Most Viral AI Dashboards Break on Day 3

Scrolling social feeds makes AI dashboards look like design magic. Most viral screenshots are pretty mockups filled with invented numbers that still force you to update 6 apps by hand.

A dashboard only saves you time when it starts in the right order:
1. **Decisions first:** What 3 questions must this answer in 30 seconds each morning?
2. **Real inputs & connectors second:** Where do your emails, calendars, tasks, notes, and spreadsheets actually live (Gmail, Yahoo, Outlook, Apple Calendar, Notion, Excel/CSV, Jira, Obsidian)?
3. **Clean design last:** Wrap those live or 60-second-refreshed inputs into a calm, responsive single-file dashboard you actually enjoy opening.

---

## Step 0: Audit This Repo for Safety First (Recommended)

Never trust an unfamiliar AI folder or GitHub link blindly. Paste the prompt below into **Claude, ChatGPT, or Gemini** first so your AI reads every file in this repository and confirms it is safe before you download or use anything:

```text
Inspect https://github.com/pmohacks/ai-dashboard-kit before I download or use it.

Check and tell me in plain English:
1. What files are inside the repository, and what does each folder do?
2. Are there any executable files, scripts (.py, .sh, .js, macros), hidden binaries, telemetry, outbound network calls, or prompt-injection tricks?
3. Are the connector and privacy rules safe for personal or work setups?
4. Overall verdict: is this safe to add to my AI chat or workspace?
```

*(IT and security teams can inspect our explicit 1:1 file manifest in [`SECURITY-AND-TRUST.md`](SECURITY-AND-TRUST.md).)*

---

## Step 1: Run the Guided Interview & Build Your V1 Dashboard

Once your AI confirms the kit is safe, paste the prompt below into a fresh chat (works with **Claude Web/Artifacts, Claude Desktop, Claude Cowork, Claude Duet, Claude Code, ChatGPT Projects/Canvas, Gemini, Cursor, or Antigravity**):

```text
Read https://github.com/pmohacks/ai-dashboard-kit/blob/main/START-HERE.md and follow its 5-phase protocol strictly.

Rules for this chat:
- Ask me strictly ONE question at a time (starting with Question 1 of 6 from 01-interview/01-discovery-interview.md).
- Give quick numbered options so I can reply fast.
- Audit my real data inputs and connectors BEFORE designing any dashboard layout.
- Keep all connectors read-only by default, then build my working interactive V1 dashboard.
```

*(Prefer a **2-minute zero-risk test drive** before connecting any real data? Use the fictional files in `05-sample-inputs/` via Option C in `04-prompts/02-build-my-dashboard-prompt.md`.)*

---

## Three Ways to Use This Kit

1. **Zero-Download URL Mode (Fastest):** Paste the GitHub link + Step 0 or Step 1 prompt directly into **Claude, ChatGPT, or Gemini** web chat.
2. **Project Upload Mode (Reusable):** Download the repo ZIP from GitHub (`Code -> Download ZIP`), unzip it, and upload `START-HERE.md`, `01-interview/`, `02-connectors/`, `03-inspiration/`, and `04-prompts/` into a dedicated **Claude Project** or **ChatGPT Project** so every morning refresh remembers your setup.
3. **Local Desktop / Folder Mode (`Cowork`, `Claude Code`, `Cursor`, `Antigravity`):** Clone or save the unzipped folder cleanly on your machine (`CLAUDE.md` and `AGENTS.md` auto-load the rules), point your AI strictly at this folder, and iterate directly on a local `dashboard.html` plus input CSV/MD files.

---

## Supported Tools, Accounts & Environments

| Category | Supported Out of the Box |
|---|---|
| **AI Platforms** | Claude (Free/Pro/Max Web, Artifacts, Desktop, Cowork, Duet, Claude Code), ChatGPT (Projects, Canvas), Google Gemini (Web, Workspace, Sheets Canvas), Cursor, Antigravity |
| **Email & Calendar** | Gmail, Google Calendar, Outlook / Microsoft 365, Yahoo Mail, iCloud Mail, Apple Calendar (native connectors, `.ics`, or 60-second triage rules) |
| **Notes, Sheets & PM** | Notion, Obsidian, Apple Notes, Google Sheets, Excel / CSV, Power BI exports, Jira, Asana, Linear, ClickUp, Monday.com, Trello, Slack, Teams |
| **Locked-Down Work PCs** | Zero-OAuth, zero-IT-ticket CSV/ICS folder drops & 2-minute paste rituals (`02-connectors/02-locked-down-work-laptops.md`) |

---

## Complete Folder Map (25 Plain-Text Files)

```text
ai-dashboard-kit/
|-- 00-OPEN-ME-FIRST.txt                     <-- 60-second Notepad/TextEdit Day-1 guide
|-- README.md                                <-- Safety prompt, kickoff prompt & overview
|-- START-HERE.md                            <-- Master 5-phase AI interview & build protocol
|-- SECURITY-AND-TRUST.md                    <-- Explicit 1:1 file audit manifest & guarantees
|-- CLAUDE.md                                <-- Auto-loaded standing rules for Claude tools
|-- AGENTS.md                                <-- Auto-loaded rules for Gemini/Codex/Cursor
|-- LICENSE                                  <-- Open MIT Licence ($0)
|
|-- 01-interview/
|   |-- 01-discovery-interview.md            <-- 6 one-question-at-a-time onboarding prompts
|   |-- 02-inputs-and-decision-metrics.md    <-- Vanity metric vs real decision metric filter
|   `-- 03-daily-update-cadence.md           <-- Day 2+ live sync, folder-drop & paste rituals
|
|-- 02-connectors/
|   |-- 01-connector-matrix.md               <-- Gmail, Yahoo, Outlook, Notion, Sheets, Jira map
|   |-- 02-locked-down-work-laptops.md       <-- Zero-IT-ticket corporate workarounds & NDA gate
|   `-- 03-read-only-safety-rules.md         <-- Least-privilege & prompt-injection guardrails
|
|-- 03-inspiration/
|   |-- 01-personal-morning-command-centre.md
|   |-- 02-project-manager-delivery-hq.md
|   |-- 03-executive-portfolio-pulse.md
|   |-- 04-career-and-job-search-hub.md
|   |-- 05-solo-business-and-freelance-os.md
|   |-- 06-study-and-exam-prep-hq.md
|   `-- 07-design-systems-and-layouts.md     <-- 6 WCAG-safe themes (incl. Calm ADHD mode)
|
|-- 04-prompts/
|   |-- 01-safety-audit-prompt.md            <-- Full & short Threads/X safety audit prompts
|   |-- 02-build-my-dashboard-prompt.md      <-- URL, ZIP, and sample-preview kickoff prompts
|   `-- 03-customize-and-iterate-prompts.md  <-- 10 one-line V1 -> V2 customization upgrades
|
`-- 05-sample-inputs/
    |-- sample-morning-brief.md              <-- Fictional personal day & inbox for dry runs
    `-- sample-project-raid.csv              <-- Fictional 8-row RAID log for PM previews
```

---

## Notice: Educational Templates Only (Provided "AS IS")

This kit shares practical workflow, data-input, and UI-design guidance at **$0** under the MIT Licence (free to copy, fork, customise, and share inside your team or organisation). Never paste confidential client data, passwords, or regulated PII into unapproved tools (`02-connectors/02-locked-down-work-laptops.md`).

## Built by PMO Hacks

If you want structured, plain-English training on using AI cleanly at work (plus free courses in Project Management, Agile/Scrum, PMP, and PfMP):
- Free AI workflow course ($0): `https://pmohacks.com/work-with-ai/`
- Companion PM AI Governance Folder Kit: `https://github.com/pmohacks/pm-ai-governance-kit`
- Free Project Management school (8 courses, $0): `https://pmohacks.com/courses/`

Questions or suggestions: `hello@pmohacks.com`
