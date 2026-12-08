# Visual Design Systems, Built-In Mockups & Layout Rules

Visual polish makes you *want* to open your dashboard every morning. Pick **one** of the 3 visual mockups below, upload **1 to 2 inspiration screenshots** of your own (Option 4), or choose one of the 3 extra text-spec systems during Question 6.

---

## Mandatory Build Rules (For Any Chosen Style)

1. **The 3-Colour + 1-Font Brief Rule:** Pretty dashboards come from restraint, not giant prompts. Use at most **3 core colours** (neutral surface, dark ink, and 1 primary accent plus subtle status pills) and **1 clean font family** (`-apple-system` / system sans + `tabular-nums`).
2. **Contrast & Readability (WCAG 2.2 AA):** All body text and key numbers must maintain at least `4.5:1` contrast against their card surface.
3. **Mobile & iPhone Home Screen Friendly:** Collapse cleanly from desktop (`1200px+` multi-column grid) down to narrow mobile (`360px` single-column stack) with zero horizontal scrolling.
4. **Zero Fake KPI Badges:** Always stamp `[SAMPLE DATA]` or `[YOUR DATA]` visibly in the header so nobody mistakes demo figures for live numbers.
5. **Tweak One Element at a Time:** Build V1 cleanly first, then refine step by step (**Spacing -> Colours -> Card Labels**).
6. **Single-File Delivery:** Generate V1 as a live Artifact/Canvas OR one standalone `dashboard.html` with zero external CDN or build-tool dependencies.
7. **Built-In Look Switcher & Instant Filter (Recommended Upgrade):** Include a lightweight top-right **Style Toggle** (`Soft Bento` / `Calm Warm Paper` / `Dark Slate`) plus a keyboard-accessible search/filter bar inside single-file V1 builds (`prefers-reduced-motion` friendly, zero frameworks).

---

## 3 Visual Mockups Included in This Folder

### Style 1: Soft Bento Pastel Morning OS
![Style 1: Soft Bento Pastel Morning OS](mockups/style-1-soft-bento-morning.png)
- **File:** `03-inspiration/mockups/style-1-soft-bento-morning.png`
- **Palette:** Canvas `#F7F5F2`, Card `#FFFFFF`, Sage `#2E6F5E` / `#E6F3EE`, Warm Amber `#B45309` / `#FEF3E2`, Slate Ink `#1F2937`.
- **Best for:** Morning Command Centres, personal Life OS, calm daily planning without harsh edges.

### Style 2: Calm ADHD Warm Paper
![Style 2: Calm ADHD Warm Paper](mockups/style-2-calm-adhd-focus.png)
- **File:** `03-inspiration/mockups/style-2-calm-adhd-focus.png`
- **Palette:** Warm Stone `#F5F2EB`, Crisp Card `#FFFFFF`, Border `#E2DDD2`, Text `#1C1917`, Focus Cobalt `#1D4ED8`.
- **Best for:** Reducing overwhelm (`max 3` visible zones above the fold, huge clarity on *"Do This First"*, collapsed backlog drawer below).

### Style 3: Executive Dark Slate Delivery HQ
![Style 3: Executive Dark Slate Delivery HQ](mockups/style-3-executive-dark-slate.png)
- **File:** `03-inspiration/mockups/style-3-executive-dark-slate.png`
- **Palette:** Canvas `#0B1120`, Card `#111827`, Border `#1F2937`, Text `#F8FAFC`, Cyan Accent `#22D3EE`, Red `#F87171`, Amber `#FBBF24`, Green `#34D399`.
- **Best for:** Project Delivery HQ, Executive Portfolio Pulse, filterable RAID registers, and high-density tables.

---

## Option 4: Upload Your Own Inspiration Screenshots

Want a custom aesthetic you saw on Threads, Pinterest, or Dribbble?
1. Upload **1 to 2 screenshots** during Question 6.
2. Tell your AI: *"Match the layout density and colour mood of these screenshots using max 3 colours and 1 font family. Do NOT copy any fake metrics from the screenshot; wire strictly my own inputs from Phase 2 and label everything clearly."*

---

## 3 Additional Text-Spec Themes

### 4. Swiss Editorial
- **Palette:** Canvas `#F8FAFC`, Card `#FFFFFF`, Border `#CBD5E1` (`1px`, `4px` radius), Ink `#0F172A`, Accent Navy `#1E3A8A`, Alert Vermilion `#C2410C`.
- **Layout:** Asymmetric `12-column` architectural grid (`8` primary + `4` sidebar) with crisp left accent borders.

### 5. Warm Paper & Ink
- **Palette:** Canvas `#FAF7F2`, Card `#FFFDF9`, Border `#E7E0D3`, Ink `#292524`, Muted `#78716C`, Ink Navy `#1E3A5F`.
- **Layout:** Centred `max-width: 1080px` reading-first morning briefing desk layout.

### 6. High-Contrast Terminal
- **Palette:** Canvas `#09090B`, Card `#18181B`, Border `#3F3F46`, Text `#FAFAFA`, Monospace Accent `#22C55E`, Warning `#FACC15`, Critical `#F87171`.
- **Layout:** Tight monospace key-value rows with `[PASS]` / `[WARN]` / `[BLOCKED]` inline status tags and instant top search bar.
