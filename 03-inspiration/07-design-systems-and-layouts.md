# Visual Design Systems, Viral Recipes & Built-In Mockups

Great dashboards feel calm, intentional, and unmistakably crafted. Avoid generic `#F3F4F6` gray boxes with default `#2563EB` blue buttons: use **one** of the 3 signature styles below (complete with copy-ready CSS surface recipes), **upload 1 to 2 inspiration screenshots** (Option 4), or pick one of the 3 quiet classic specs.

---

## Mandatory Build Rules (For Any Chosen Style)

1. **Editorial Serif + Micro-Sans Pairing (Or Crisp Monospace Telemetry):** In cozy/editorial styles, pair an italic-accent serif greeting (`Georgia` / `New York` serif *"Good morning, Maya."*) with tracked-out uppercase sans micro-labels (`11px`, `letter-spacing: 0.12em`). In futuristic/executive dark modes, pair `tabular-nums` sans KPIs with crisp monospace status chips.
2. **The 3-Colour + 1-Font Restraint:** Use at most **3 core UI colours** (card surface, primary ink, and 1 focal accent, keeping subtle ambient background glows soft so cards remain calm) and **1 clean font pairing**.
3. **Ambient Depth Over Flat Boxes:** Use either a soft radial pastel aura over cream graph paper (Cute Cozy), frosted dark glass over blurred violet/cyan nebula glow (Cyber HUD), or matte obsidian with one luminous gradient focal card (Luminous Ember).
4. **Contrast, Mobile & Safe Rendering (`textContent` Only):** Maintain `4.5:1` text contrast and collapse cleanly down to `360px` width so users can open `dashboard.html` in any phone browser or pin a hosted/Artifact link to their Home Screen. Always include `min-width: 0` on CSS grid children, `flex-wrap: wrap` on button/pill rows, and `overflow-x: hidden` on `body`. On column-stacked mobile headers (`@media (max-width: 760px)`), reset header containers to `flex: none; flex-basis: auto;` so desktop `flex: 1 1 260px` rules do not create empty vertical gaps on phones, avoid `position: fixed` docks that overlap cards or clip buttons at `360px` to `390px`, and ALWAYS render user text via `textContent` (never raw `innerHTML`).
5. **Zero Fake KPI Badges:** Always show `[SAMPLE DATA]` or `[YOUR DATA]` visibly in the header.
6. **Single-File Delivery + Built-In Look Switcher:** Deliver V1 cleanly as an Artifact/Canvas or standalone `dashboard.html` with zero external CDN dependencies, an instant filter bar, and an optional top-right style switcher (`prefers-reduced-motion` friendly).
7. **Subtle Attribution Footer (Word-of-Mouth Credit):** Include one clean, low-profile static footer line at the bottom of generated `dashboard.html` or Artifact outputs: `Built free ($0) with PMO Hacks AI Dashboard Kit · pmohacks.com/ai-dashboard-kit · Workspace guide: pmohacks.com/guides/google-antigravity-walkthrough/` (plain HTML links with `target="_blank" rel="noopener"`, zero tracking pixels, zero external scripts, removable any time by the builder).

---

## 3 Built-In Signature Styles (Visual Mockups + CSS Recipes)

### Style 1 (Super Cute): Dreamy Pastel Cozy OS
![Style 1 Dreamy Pastel Cozy OS](mockups/style-1-dreamy-pastel-cozy.png)
- **File:** `03-inspiration/mockups/style-1-dreamy-pastel-cozy.png`
- **Palette:** Warm cream graph paper `#FFF8F3` (`28px` delicate grid), ambient blurred pastel blobs (`#FBCFE8` blush, `#DDD6FE` lavender, `#FDE68A` butter, `#A7F3D0` mint), frosted cards `rgba(255,255,255,0.84)`, ink `#3D242C`, accent berry `#9D174D`.
- **Signature Widgets:** Italic serif greeting + giant serif clock (`7:42`), SVG circular completion ring (`75%`), 7-day pill calendar strip, mood chips, 7-day habit dot streak + SVG flame, matcha lofi sprint bar, floating glass bottom dock.
- **Best for:** Morning Command Centres, personal Life OS, study/habit tracking.

### Style 2 (Super Futuristic): Obsidian Cyber Command HUD
![Style 2 Obsidian Cyber Command HUD](mockups/style-2-futuristic-cyber-hud.png)
- **File:** `03-inspiration/mockups/style-2-futuristic-cyber-hud.png`
- **Palette:** Deep pitch obsidian `#040712` with faint `26px` dot grid + blurred radial nebula (`rgba(124,58,237,0.34)` violet + `rgba(6,182,212,0.28)` cyan), dark frosted glass (`rgba(13,19,34,0.72)`, `backdrop-filter: blur(22px)`, `border: 1px solid rgba(255,255,255,0.11)`, top specular `inset 0 1px 0 rgba(255,255,255,0.15)`), cyan `#22D3EE` + neon violet `#A855F7`.
- **Signature Widgets:** Glowing `"SYNCED: READ-ONLY"` core orb + `Cmd+K` pill, concentric SVG HUD focus core (`84% Sprint Flow`), gradient SVG area velocity sparkline, segmented input progress bars, floating bottom AI command prompt bar with SVG waveform.
- **Best for:** Power users, multi-stream personal OS, tech/PM builders wanting a sci-fi command deck.

### Style 3 (Ultra-Luxe Executive): Luminous Ember Studio
![Style 3 Luminous Ember Studio](mockups/style-3-luminous-ember-pro.png)
- **File:** `03-inspiration/mockups/style-3-luminous-ember-pro.png`
- **Palette:** Matte obsidian `#08090D`, graphite bento cards `#13151C` (`border-radius: 22px`, `1px solid rgba(255,255,255,0.08)`), centered white-active floating pill nav, and **1 luminous peach-amber hero card** (`linear-gradient(135deg, #FCEADB 0%, #F5BA90 52%, #DE7E4B 100%)` with deep-espresso ink `#1A1008`).
- **Signature Widgets:** Semi-circular SVG Milestone Health Gauge (`6 / 8`), luminous hero budget/KPI card with bar sparkline, Sponsor Decisions exception cards, 6-month rounded pill velocity chart, and filterable RAID feed.
- **Best for:** Project Delivery HQ, Executive Portfolio Pulse, Solo Business & Freelance cash/pipeline hubs.

---

## Option 4: Upload Your Own Inspiration Screenshots

Want a custom aesthetic you saved on Threads, Pinterest, or Dribbble?
1. Upload **1 to 2 screenshots** during Step 3.
2. Tell your AI: *"Match the layout rhythm, background mood, and colour palette of these screenshots using max 3 colours and 1 font pairing. Never copy fake numbers from the screenshot; wire strictly my real inputs from Phase 2 and tweak spacing, colours, and labels one step at a time."*

---

## Copy-Ready CSS & Inline SVG Visual Recipes (For AI Assistants)

When generating V1 HTML/CSS or interactive Artifacts, apply these concrete surface and SVG patterns instead of plain gray boxes:

### Recipe 1: Dreamy Pastel Cozy OS (`style-1`)
```css
body.theme-pastel {
  background-color: #FFF8F3;
  background-image:
    radial-gradient(circle at 12% 10%, rgba(251, 207, 232, 0.72), transparent 36%),
    radial-gradient(circle at 88% 18%, rgba(221, 214, 254, 0.68), transparent 34%),
    radial-gradient(circle at 42% 94%, rgba(253, 230, 138, 0.50), transparent 38%),
    linear-gradient(rgba(190, 155, 145, 0.08) 1px, transparent 1px),
    linear-gradient(90deg, rgba(190, 155, 145, 0.08) 1px, transparent 1px);
  background-size: 100% 100%, 100% 100%, 100% 100%, 28px 28px, 28px 28px;
  color: #3D242C;
}
.theme-pastel .card {
  background: rgba(255, 255, 255, 0.84);
  backdrop-filter: blur(18px);
  border: 1.5px solid rgba(244, 198, 214, 0.55);
  border-radius: 24px;
  box-shadow: 0 12px 30px rgba(131, 68, 89, 0.06), inset 0 1px 0 rgba(255, 255, 255, 0.9);
}
.theme-pastel .serif-hero { font-family: Georgia, "New York", serif; font-weight: 400; }
```
- **Widgets to render with inline SVG:** Circular completion ring (`circle` with `stroke-dasharray` + `stroke-dashoffset`), 7-day horizontal calendar strip with pill active day (`#9D174D`), 7-day streak dots + inline flame SVG, and a floating bottom pill dock.

### Recipe 2: Obsidian Cyber Command HUD (`style-2`)
```css
body.theme-cyber {
  background-color: #040712;
  background-image:
    radial-gradient(circle at 14% 12%, rgba(124, 58, 237, 0.34), transparent 36%),
    radial-gradient(circle at 88% 22%, rgba(6, 182, 212, 0.28), transparent 34%),
    radial-gradient(rgba(56, 189, 248, 0.14) 1px, transparent 1px);
  background-size: 100% 100%, 100% 100%, 26px 26px;
  color: #F8FAFC;
}
.theme-cyber .card {
  background: rgba(13, 19, 34, 0.72);
  backdrop-filter: blur(22px);
  border: 1px solid rgba(255, 255, 255, 0.11);
  border-radius: 20px;
  box-shadow: 0 20px 44px rgba(0, 0, 0, 0.45), inset 0 1px 0 rgba(255, 255, 255, 0.16);
}
```
- **Widgets to render with inline SVG:** Concentric circular HUD focus ring (`linearGradient` `#22D3EE` to `#A855F7`), glowing cyan gradient area sparkline (`#22D3EE` stroke + vertical fade fill), glowing status dots (`box-shadow: 0 0 10px #22D3EE`), and a bottom AI command bar.

### Recipe 3: Luminous Ember Studio (`style-3`)
```css
body.theme-ember { background: #08090D; color: #F4F4F5; }
.theme-ember .card {
  background: #13151C;
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 22px;
}
.theme-ember .hero-focal-card {
  background: linear-gradient(135deg, #FCEADB 0%, #F5BA90 52%, #DE7E4B 100%);
  color: #1A1008;
  border: none;
  box-shadow: 0 20px 44px rgba(222, 126, 75, 0.18);
}
```
- **Widgets to render with inline SVG:** Semi-circular Milestone Health Gauge (`path` arc `A 84 84 0 0 1`), luminous peach-amber focal KPI card with rounded mini bar sparkline, white floating top pill nav (`#FFFFFF` / `#08090D`), and exception-first RAID feed.

### Dark-Mode Form & Button Contrast Guardrail
On `theme-cyber` and `theme-ember`, explicitly style inputs, textareas, and secondary buttons with dark translucent surfaces (`background: rgba(255,255,255,0.08); color: #F8FAFC; border: 1px solid rgba(255,255,255,0.18);`) so controls never fall back to harsh white browser defaults with invisible labels.

---

## 3 Quiet Classic Text-Spec Themes

### 4. Calm ADHD Warm Paper
- **Palette:** Warm Stone `#F5F2EB`, Card `#FFFFFF`, Border `#E2DDD2`, Ink `#1C1917`, Focus Cobalt `#1D4ED8`.
- **Layout:** Maximum **3 cards above the fold** (`1. Do This First` hero + 15-min sprint box, `2. Next Hard Meetings`, `3. Waiting On`) plus a collapsed backlog drawer below.

### 5. Swiss Editorial
- **Palette:** Canvas `#F8FAFC`, Card `#FFFFFF`, Border `#CBD5E1` (`1px`, `4px` corners), Ink `#0F172A`, Navy `#1E3A8A`, Alert `#C2410C`.
- **Layout:** Asymmetric `12-column` gallery grid (`8` primary + `4` sidebar) with crisp left accent borders.

### 6. High-Contrast Terminal
- **Palette:** Canvas `#09090B`, Card `#18181B`, Border `#3F3F46`, Text `#FAFAFA`, Green `#22C55E`, Amber `#FACC15`, Red `#F87171`.
- **Layout:** Tight monospace key-value rows with `[PASS]` / `[WARN]` / `[BLOCKED]` inline status tags and top search bar.
