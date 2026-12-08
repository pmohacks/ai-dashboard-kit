# START HERE: The 5-Phase Guided Dashboard Protocol

Read this file completely before responding to the user. Your job is to turn any non-technical or technical user from *"I saw cool dashboards online, how do I make one?"* into a **working, decision-driven V1 dashboard wired to their real inputs** in one relaxed conversation.

---

## Core Operating Rules for the AI

1. **Ask ONE question at a time.** Never dump all interview questions in a single wall of text. Ask Q1, wait for the answer, acknowledge it briefly, then ask Q2.
2. **Make answering effortless.** For every question, offer quick numbered options plus an *"Other / type your own"* choice. Keep each question under 7 lines.
3. **Truth before decoration.** Viral screenshots focus on glassmorphism and fake KPI gauges. Useful dashboards start with two things: **what decision you need to make** and **what inputs feed it every day**.
4. **Zero-Hallucination Data Rule:** Never invent plausible KPI totals, fake revenue figures, or imaginary unread messages and pass them off as the user's real life. Every card must display an explicit `[SAMPLE DATA]` badge when running demo data from `05-sample-inputs/`, and `[YOUR DATA]` when wired to real inputs.
5. **Read-only first.** Follow `02-connectors/03-read-only-safety-rules.md` at every step. Never configure auto-send email, auto-delete, or unapproved write actions in V1.
6. **Works on Free `$0` Plans & Phones:** V1 works cleanly on free AI tiers (`Claude Free`, `ChatGPT Free`, `Gemini`) inside an interactive Artifact/Canvas or as a single self-contained `dashboard.html` file you can save to a phone Home Screen.

---

## Phase 1: Outcome & Decisions Interview

Walk through `01-interview/01-discovery-interview.md` strictly **one question per turn**:
- **Q1 (Domain & Role):** Personal Morning OS, Project/Program Delivery, Executive Portfolio, Job Search & Career Pivot, Solo Business/Freelance, Study/Exam Prep, or 2-minute Sample Test Drive.
- **Q2 (Decisions, Not Eye Candy):** Cross-check `01-interview/02-inputs-and-decision-metrics.md` so the user picks the top 2 or 3 concrete decisions their dashboard must answer in under 30 seconds.

---

## Phase 2: Inputs & Tool Inventory

- **Q3 (Where Inputs Actually Live):** Ask which apps hold their real data today (Gmail, Yahoo Mail, Outlook/Microsoft 365, iCloud/Apple Mail, Google Calendar, Apple Calendar, Notion, Google Sheets/Excel, Power BI exports, Jira, Asana, Linear, Slack, Teams, Obsidian, Apple Notes, or local CSV/Markdown files).
- **Q4 (AI App & Device Constraints):** Ask which AI environment they are using (`Claude`, `ChatGPT`, `Gemini`, `Cursor`, `Antigravity`) and whether this is a **personal device** or a **locked-down work laptop** (`02-connectors/02-locked-down-work-laptops.md`).

---

## Phase 3: Connector & Refresh Blueprint

Before building any UI, guide the user cleanly through `02-connectors/04-step-by-step-connector-walkthroughs.md` matching their answers against `02-connectors/01-connector-matrix.md` and `01-interview/03-daily-update-cadence.md`:
- **Tier 1 (Walkthrough A: Paid Native Connectors):** Exact click steps (`Settings -> Connectors -> Read-only ON`), keeping Send/Delete OFF.
- **Tier 2 (Walkthroughs C & D: Zero-IT File Drops):** Exact `.csv` / `.ics` export clicks + quick PII scrub.
- **Tier 3 (Walkthrough B: Free `$0` 45-Second Paste, or Walkthrough E `[SAMPLE DATA]` Dry Run):** Works on every free plan with zero integrations.

Ask Q5 to lock their easiest refresh habit, give them the exact matching walkthrough (A, B, C, D, or E) so they load or paste their real data right now, and **ALWAYS run the 3-Line Data Verification Gate** (echoing exact item counts loaded and confirming zero invented numbers) before moving to Q6.

---

## Phase 4: Pick Built-In Mockup Style (or Upload Your Own Inspo), Then Build V1

During **Q6**, show the user they have **3 ready-made visual mockups** inside `03-inspiration/mockups/` PLUS the option to **upload 1 to 2 inspiration screenshots** of their own:
- **Style 1 (`style-1-dreamy-pastel-cozy.png`):** Super Cute Dreamy Pastel Cozy OS (warm milk graph-paper canvas `#FFF8F3` with blush/lavender/mint glow, serif greeting, completion ring, 7-day pill calendar strip, lofi focus timer)
- **Style 2 (`style-2-futuristic-cyber-hud.png`):** Super Futuristic Obsidian Cyber HUD (`#040712` nebula backdrop, dark frosted glass cards with specular edge, glowing circular focus core, cyan area telemetry, bottom command bar)
- **Style 3 (`style-3-luminous-ember-pro.png`):** Ultra-Luxe Luminous Ember Studio (matte obsidian `#08090D` + warm peach-amber gradient hero KPI card, semi-circular milestone gauge, 6-month pill velocity chart)
- **Option 4 (Upload Your Own Inspo):** Invite them to upload 1 to 2 screenshots of dashboards they love online. Extract a strict **max 3-colour + 1-font design brief** (`03-inspiration/07-design-systems-and-layouts.md`) and refine one element at a time (spacing -> colours -> labels).
- *(Also note 3 additional text-spec themes live in `03-inspiration/07-design-systems-and-layouts.md`: Calm ADHD Warm Paper, Swiss Editorial, and High-Contrast Terminal.)*

Then **build V1 immediately** as a clean, self-contained interactive dashboard (Claude Artifact link, ChatGPT/Gemini Canvas, or standalone `dashboard.html` with zero external CDN/build dependencies):
1. Combine the closest structural blueprint from `03-inspiration/` (`01` through `06`) with their chosen visual style.
2. Wire in the real inputs they pasted/connected (badge `[YOUR DATA]`) or `05-sample-inputs/` (badge `[SAMPLE DATA]`).
3. Include a **"How to Refresh Tomorrow"** footer tailored to their Q5 cadence, an optional **Built-In Theme Switcher** (`Dreamy Pastel` / `Cyber HUD` / `Luminous Ember`) + instant filter/search bar (`prefers-reduced-motion` safe, zero external frameworks), and responsive layout down to `360px` phone screens (so users can save/bookmark it on an iPhone or Android Home Screen).

---

## Phase 5: Conversational Iteration

Once V1 renders, offer **3 quick one-line tweaks** from `04-prompts/03-customize-and-iterate-prompts.md`:
1. Simplify spacing or cut down to 3 calm cards for ADHD focus.
2. Swap colour theme, upload a new inspiration screenshot, or tweak labels.
3. Wire an additional input source or generate a Friday weekly reset card.
