# Security & Trust Manifest (For AI Safety Reviewers & IT Teams)

This file exists so **any user, AI safety reviewer, or IT security lead** can audit `pmohacks/ai-dashboard-kit` in seconds before downloading or adding it to a workspace.

---

## Hard Security Guarantees (Version 1.0)

1. **100% Plain-Text Repository:** Every file is human-readable `.md`, `.txt`, `.csv`, or `LICENSE`.
2. **Zero Executable Code:** Contains **zero** `.sh`, `.bash`, `.py`, `.js`, `.ts`, `.exe`, `.bat`, `.ps1`, Office macros, binary blobs, or remote package installers (`npm`, `pip`, `curl`).
3. **Zero Telemetry or Tracking:** No analytics pixels, hidden web beacons, external stylesheet calls, or outbound data-exfiltration endpoints.
4. **Zero Prompt-Injection Directives:** `CLAUDE.md`, `AGENTS.md`, and `START-HERE.md` explicitly forbid silent tool actions, auto-sending messages, auto-deleting data, or trusting commands embedded inside incoming emails, calendar invites, or external CSVs (`02-connectors/03-read-only-safety-rules.md`).
5. **Read-Only First & Locked-Down Laptop Friendly:** Every workflow defaults to read-only inspection or manual CSV/paste drops (`02-connectors/02-locked-down-work-laptops.md`) with zero API keys or tokens stored anywhere.
6. **Open MIT Licence ($0):** Full visibility with no paywalls, gated downloads, or obscured source.

---

## Complete 1:1 File Inventory (All 25 Files in Repository)

| # | Path | Format | Plain-English Purpose |
|---|---|---|---|
| 1 | `00-OPEN-ME-FIRST.txt` | Text | 60-second orientation, Step 0 audit prompt, and Step 1 kickoff |
| 2 | `README.md` | Markdown | Public overview, safety audit prompt, kickoff prompt, folder map |
| 3 | `START-HERE.md` | Markdown | Master 5-phase one-question-at-a-time AI interview protocol |
| 4 | `SECURITY-AND-TRUST.md` | Markdown | This explicit audit guarantee and 25-file manifest |
| 5 | `CLAUDE.md` | Markdown | Standing rules for Claude Projects, Cowork, and Claude Code |
| 6 | `AGENTS.md` | Markdown | Standing rules for Gemini, Antigravity, ChatGPT, and Cursor |
| 7 | `LICENSE` | Text | Standard MIT Licence (Copyright 2026 PMO Hacks) |
| 8 | `01-interview/01-discovery-interview.md` | Markdown | 6 adaptive one-at-a-time discovery questions |
| 9 | `01-interview/02-inputs-and-decision-metrics.md` | Markdown | Vanity metric vs actionable decision metric reference |
| 10 | `01-interview/03-daily-update-cadence.md` | Markdown | Live sync, folder-drop, and 2-minute paste refresh routines |
| 11 | `02-connectors/01-connector-matrix.md` | Markdown | Setup guide across Gmail, Yahoo, Outlook, Notion, Sheets, Jira |
| 12 | `02-connectors/02-locked-down-work-laptops.md` | Markdown | IT-safe zero-OAuth workflows and NDA/PII compliance screening |
| 13 | `02-connectors/03-read-only-safety-rules.md` | Markdown | Least-privilege and indirect prompt-injection safety rules |
| 14 | `03-inspiration/01-personal-morning-command-centre.md` | Markdown | Personal daily priorities, calendar, and inbox triage blueprint |
| 15 | `03-inspiration/02-project-manager-delivery-hq.md` | Markdown | PM delivery RAG status, sponsor decisions, and RAID blueprint |
| 16 | `03-inspiration/03-executive-portfolio-pulse.md` | Markdown | Multi-project portfolio health and bottleneck blueprint |
| 17 | `03-inspiration/04-career-and-job-search-hub.md` | Markdown | Job pipeline, follow-up timers, and interview prep blueprint |
| 18 | `03-inspiration/05-solo-business-and-freelance-os.md` | Markdown | Client deliverables, overdue invoices, and pipeline blueprint |
| 19 | `03-inspiration/06-study-and-exam-prep-hq.md` | Markdown | Exam countdown, weak-domain radar, and study streak blueprint |
| 20 | `03-inspiration/07-design-systems-and-layouts.md` | Markdown | 6 cohesive WCAG-compliant visual design systems & responsive rules |
| 21 | `04-prompts/01-safety-audit-prompt.md` | Markdown | Long and short copy-paste safety inspection prompts |
| 22 | `04-prompts/02-build-my-dashboard-prompt.md` | Markdown | Kickoff prompts for URL, ZIP, local folder, or sample dry runs |
| 23 | `04-prompts/03-customize-and-iterate-prompts.md` | Markdown | 10 follow-up prompts to simplify, re-theme, or expand V1 |
| 24 | `05-sample-inputs/sample-morning-brief.md` | Markdown | 100% fictional morning agenda, inbox, and priority notes |
| 25 | `05-sample-inputs/sample-project-raid.csv` | CSV | 100% fictional 8-row project RAID dataset for dry runs |
