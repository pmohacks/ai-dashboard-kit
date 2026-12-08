# Visual Design Systems & Responsive Layout Rules

Visual polish makes you *want* to open your dashboard every morning. Pick **one** cohesive system below during Q6 instead of mixing random gradients and rainbow badges.

---

## Mandatory Build Rules (For Any Chosen Style)
1. **Contrast & Readability (WCAG 2.2 AA):** All body text and key numbers must maintain at least `4.5:1` contrast against their card surface.
2. **Mobile & Laptop Responsive:** Must collapse cleanly from desktop (`1200px+` multi-column grid) down to narrow mobile (`360px` single-column stack) with zero horizontal scrollbars.
3. **Tabular Numbers:** Apply `font-variant-numeric: tabular-nums` to all KPI counts, dates, hours, and currency columns so figures align vertically.
4. **Status Semantic Restraint:** Reserve Red (`#B91C1C` / `#EF4444`) strictly for genuine overdue/blocked items and Amber (`#B45309` / `#F59E0B`) for items needing attention soon. Everything neutral stays calm.
5. **Single-File Delivery:** Generate V1 as a self-contained Artifact/Canvas view or single standalone `dashboard.html` file using system/clean sans + monospace typography stacks so it renders offline immediately without build tools or external CDN dependencies.

---

## 6 Named Design Systems (Pick One by Name)

### 1. Calm ADHD Single-Focus
- **Vibe:** Warm paper calm, zero visual noise, maximum clarity on what matters right now.
- **Palette:** Canvas `#F5F2EB`, Card `#FFFFFF`, Border `#E2DDD2`, Text `#1C1917`, Muted `#57534E`, Primary Accent `#1D4ED8`, Positive `#15803D`, Alert `#B45309`.
- **Layout:** Maximum 4 cards visible on initial viewport. Generous `24px` card padding, `16px+` body font, clear *"Do This First"* hero strip at the top.

### 2. Swiss Editorial
- **Vibe:** Crisp architectural publication, high-authority boardroom clarity.
- **Palette:** Canvas `#F8FAFC`, Card `#FFFFFF`, Border `#CBD5E1` (`1px` crisp lines, `4px` sharp corners), Primary Ink `#0F172A`, Accent Navy `#1E3A8A`, Alert Vermilion `#C2410C`.
- **Layout:** Asymmetric `12-column` grid (`8` primary + `4` sidebar), bold typographic hierarchy (`clamp` display headers), subtle left accent rules.

### 3. Executive Dark Slate
- **Vibe:** Low-glare control room built for early mornings or long delivery days.
- **Palette:** Canvas `#0B1120`, Elevated Card `#111827`, Border `#1F2937`, Text `#F8FAFC`, Secondary `#94A3B8`, Accent Cyan `#06B6D4`, Signal Amber `#F59E0B`, Signal Green `#10B981`.
- **Layout:** Top 4-KPI summary band (`grid-template-columns: repeat(auto-fit, minmax(200px, 1fr))`), compact decision queue + sortable table below.

### 4. Warm Paper & Ink
- **Vibe:** Quiet notebook and morning briefing desk feel.
- **Palette:** Canvas `#FAF7F2`, Card `#FFFDF9`, Border `#E7E0D3`, Ink `#292524`, Muted `#78716C`, Ink Navy `#1E3A5F`, Warm Terracotta `#B45309`.
- **Layout:** Reading-friendly `max-width: 1080px` centred column, serif editorial headings paired with crisp sans/monospace metadata tags.

### 5. Soft Bento Studio
- **Vibe:** Approachable modular Apple-inspired bento grid.
- **Palette:** Canvas `#F2F4F7`, Card `#FFFFFF` (`16px` radius, subtle shadow `0 1px 3px rgba(15,23,42,0.06)`), Text `#111827`, Accent Indigo `#4338CA`, Mint Pill `#DCFCE7` / `#166534`.
- **Layout:** Modular bento tiles of varied width (`2x1` hero priority card + `1x1` schedule, inbox, and streak tiles).

### 6. High-Contrast Terminal
- **Vibe:** Ultra-fast keyboard-style telemetry readout with zero decorative fluff.
- **Palette:** Canvas `#09090B`, Card `#18181B`, Border `#3F3F46`, Text `#FAFAFA`, Monospace Accent `#22C55E`, Warning `#FACC15`, Critical `#F87171`.
- **Layout:** Tight monospace key-value rows, `[PASS]` / `[WARN]` / `[BLOCKED]` inline status tags, instant grep-like filter box at top.
