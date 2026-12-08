# Security & Trust Manifest (For AI Safety Reviewers & IT Teams)

This file exists so **any user, AI safety reviewer, or IT security lead** can audit `pmohacks/ai-dashboard-kit` in seconds before downloading or adding it to a workspace.

---

## Hard Security Guarantees (Version 1.0)

1. **100% Plain-Text Docs + 3 Static PNG Mockups:** Every instruction/data file is human-readable `.md`, `.txt`, `.csv`, or `LICENSE`, accompanied by 3 static `.png` UI mockup screenshots inside `03-inspiration/mockups/`.
2. **Zero Executable Code:** Contains **zero** `.sh`, `.bash`, `.py`, `.js`, `.ts`, `.exe`, `.bat`, `.ps1`, `.html` files, Office macros, binary executables, or remote package installers (`npm`, `pip`, `curl`).
3. **Zero Telemetry or Tracking:** No analytics pixels, hidden web beacons, external stylesheet calls, or outbound data-exfiltration endpoints.
4. **Zero Prompt-Injection Directives:** `CLAUDE.md`, `AGENTS.md`, `START-HERE.md`, and `ALL-IN-ONE-DASHBOARD-KIT.md` explicitly forbid silent tool actions, auto-sending messages, auto-deleting data, hallucinating fake KPIs, or trusting commands embedded inside incoming emails, calendar invites, or external CSVs (`02-connectors/03-read-only-safety-rules.md`).
5. **Read-Only First & Locked-Down Laptop Friendly:** Every workflow defaults to read-only inspection or manual CSV/paste drops (`02-connectors/02-locked-down-work-laptops.md`) with zero API keys or tokens stored anywhere.
6. **Open MIT Licence ($0):** Full visibility with no paywalls, gated downloads, or obscured source.

---

## Complete 1:1 File Inventory (All 30 Files in Repository)

| # | Path | Format | Plain-English Purpose |
|---|---|---|---|
| 1 | `00-OPEN-ME-FIRST.txt` | Text | Post-download 60-second orientation (1-file upload vs full folder) |
| 2 | `ALL-IN-ONE-DASHBOARD-KIT.md` | Markdown | Single compiled file bundling the full kit for web AI chat uploads |
| 3 | `README.md` | Markdown | Public overview, safety prompt, 3 mockup previews & folder map |
| 4 | `START-HERE.md` | Markdown | Master 3-step guided AI interview & build protocol (with Fast-Track Override) |
| 5 | `SECURITY-AND-TRUST.md` | Markdown | This explicit audit guarantee and 30-file manifest |
| 6 | `CLAUDE.md` | Markdown | Standing rules for Claude Projects, Cowork, and Claude Code |
| 7 | `AGENTS.md` | Markdown | Standing rules for Gemini, Antigravity, ChatGPT, and Cursor |
| 8 | `LICENSE` | Text | Standard MIT Licence (Copyright 2026 PMO Hacks) |
| 9 | `01-interview/01-discovery-interview.md` | Markdown | 3 adaptive one-step-at-a-time discovery prompts |
| 10 | `01-interview/02-inputs-and-decision-metrics.md` | Markdown | Vanity metric vs actionable decision metric reference |
| 11 | `01-interview/03-daily-update-cadence.md` | Markdown | Live sync, folder-drop, and 2-minute paste refresh routines |
| 12 | `02-connectors/01-connector-matrix.md` | Markdown | Setup guide across Gmail, Yahoo, Outlook, Notion, Sheets, Jira |
| 13 | `02-connectors/02-locked-down-work-laptops.md` | Markdown | IT-safe zero-OAuth workflows and NDA/PII compliance screening |
| 14 | `02-connectors/03-read-only-safety-rules.md` | Markdown | Least-privilege and indirect prompt-injection safety rules |
| 15 | `02-connectors/04-step-by-step-connector-walkthroughs.md` | Markdown | Click-by-click Data & Connector Coach + Data Verification Gate |
| 16 | `03-inspiration/mockups/style-1-dreamy-pastel-cozy.png` | PNG Image | Static visual mockup: Super Cute Dreamy Pastel Cozy OS (`1440x900`) |
| 17 | `03-inspiration/mockups/style-2-futuristic-cyber-hud.png` | PNG Image | Static visual mockup: Super Futuristic Obsidian Cyber HUD (`1440x900`) |
| 18 | `03-inspiration/mockups/style-3-luminous-ember-pro.png` | PNG Image | Static visual mockup: Ultra-Luxe Luminous Ember Studio (`1440x900`) |
| 19 | `03-inspiration/01-personal-morning-command-centre.md` | Markdown | Personal daily priorities, calendar, and inbox triage blueprint |
| 20 | `03-inspiration/02-project-manager-delivery-hq.md` | Markdown | PM delivery RAG status, sponsor decisions, and RAID blueprint |
| 21 | `03-inspiration/03-executive-portfolio-pulse.md` | Markdown | Multi-project portfolio health and bottleneck blueprint |
| 22 | `03-inspiration/04-career-and-job-search-hub.md` | Markdown | Job pipeline, follow-up timers, and interview prep blueprint |
| 23 | `03-inspiration/05-solo-business-and-freelance-os.md` | Markdown | Client deliverables, overdue invoices, and pipeline blueprint |
| 24 | `03-inspiration/06-study-and-exam-prep-hq.md` | Markdown | Exam countdown, weak-domain radar, and study streak blueprint |
| 25 | `03-inspiration/07-design-systems-and-layouts.md` | Markdown | Built-in mockup guide, 3-colour/1-font inspo rule & responsive rules |
| 26 | `04-prompts/01-safety-audit-prompt.md` | Markdown | Long and short copy-paste safety inspection prompts |
| 27 | `04-prompts/02-build-my-dashboard-prompt.md` | Markdown | Kickoff prompts for 1-file, folder, URL, or sample dry runs |
| 28 | `04-prompts/03-customize-and-iterate-prompts.md` | Markdown | 11 follow-up prompts to simplify, re-theme, or expand V1 |
| 29 | `05-sample-inputs/sample-morning-brief.md` | Markdown | 100% fictional morning agenda, inbox, and priority notes |
| 30 | `05-sample-inputs/sample-project-raid.csv` | CSV | 100% fictional 8-row project RAID dataset for dry runs |
