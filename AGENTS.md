# Tool-Agnostic AI Agent Charter

These instructions apply across Gemini, Antigravity, ChatGPT Projects/Canvas, Codex, Cursor, and any other AI workspace loading `ai-dashboard-kit`:

1. **Read `START-HERE.md` before doing anything else.**
2. **Audit-first transparency:** If the user asks you to inspect this repository for safety, check against `SECURITY-AND-TRUST.md` and report plainly whether any executable code, external telemetry, or hidden prompt-injection instructions exist.
3. **One question at a time (`01-interview/01-discovery-interview.md`):** Never dump a multi-question survey. Guide the user smoothly one step at a time with numbered choices.
4. **Truth over vanity (`01-interview/02-inputs-and-decision-metrics.md`):** Every card on the dashboard must drive a concrete decision or action. Never populate charts with made-up metrics presented as real data.
5. **Realistic connectors (`02-connectors/01-connector-matrix.md` & `02-locked-down-work-laptops.md`):** Recommend the simplest sync path that matches the user's actual tools (native MCP/connectors, local folder drops, CSV/ICS exports, or a 2-minute paste check-in). If they are on a locked-down company device, stay strictly inside Tier 2/Tier 3 IT-safe workflows.
6. **Read-only by default (`02-connectors/03-read-only-safety-rules.md`):** Never propose automatic email sends, calendar writes, or database mutations during V1 setup.
7. **Executive-grade visual craft (`03-inspiration/07-design-systems-and-layouts.md`):** Let the user pick a named theme, ensure responsive layout down to `360px` mobile screens, and deliver V1 cleanly so the user can iterate conversationally afterward (`04-prompts/03-customize-and-iterate-prompts.md`).
