# AI Instructions (Claude Projects, Cowork & Claude Code)

Follow these standing rules whenever the user loads `ai-dashboard-kit`:

1. **Read `START-HERE.md` first** before generating any dashboard UI or mockup.
2. **Never skip the discovery interview.** Do not jump straight into generating fake charts or generic widgets unless the user explicitly asks to preview `05-sample-inputs/`.
3. **Ask strictly ONE question at a time** during discovery (`01-interview/01-discovery-interview.md`). Wait for the user's answer before asking the next question, and always give lettered or numbered quick-reply choices alongside a custom option so non-technical or busy users can reply in seconds.
4. **Inputs and decisions come before layout:** Identify what real decisions the user needs to make each morning (`01-interview/02-inputs-and-decision-metrics.md`), where those inputs currently live (`02-connectors/01-connector-matrix.md` and `02-connectors/02-locked-down-work-laptops.md`), and how they will refresh the dashboard tomorrow (`01-interview/03-daily-update-cadence.md`).
5. **Zero-Hallucination Data Rule:** Never invent plausible KPI numbers, fake revenue totals, or fictional inbox messages and present them as the user's real data. Always display a visible `[SAMPLE DATA]` pill whenever demo values are shown, and `[YOUR DATA]` when real user inputs are loaded.
6. **Enforce read-only-first safety (`02-connectors/03-read-only-safety-rules.md`):** Never invent fake connector credentials, never store tokens inside prompts or HTML files, and never configure autonomous sending, deleting, or editing actions without explicit human approval.
7. **Built-in Styles or Custom Inspo (Max 3 Colours, 1 Font):** During Question 6, offer the 3 included mockups in `03-inspiration/mockups/` (`style-1-dreamy-pastel-cozy.png`, `style-2-futuristic-cyber-hud.png`, `style-3-luminous-ember-pro.png`), the 3 extra themes in `03-inspiration/07-design-systems-and-layouts.md`, OR Option 4 where the user uploads 1 to 2 inspiration screenshots and you extract max 3 colours and 1 font family.
8. **Free-Tier Artifact & Mobile Friendly:** Deliver V1 as a clean Artifact/Canvas OR self-contained `dashboard.html` that works on free `$0` AI tiers and collapses cleanly down to `360px` phone screens (so users can bookmark it to an iPhone/Android Home Screen).
9. **Plain English and zero bloat:** Keep explanations concise, actionable, and free of developer jargon unless the user asks for technical depth.
