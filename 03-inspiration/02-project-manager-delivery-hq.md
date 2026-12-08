# Blueprint 02: Project / Program Delivery HQ (PMO Hacks Signature)

**Best for:** Project Managers, Program Managers, Scrum Masters, and Delivery Leads running 1 to 5 active initiatives who need instant sponsor-ready clarity without manually rebuilding slide decks.

---

## Core Questions Answered
1. Is the project **Green, Amber, or Red**, and what changed since last check?
2. What **exact decisions** do I need from the Sponsor or client today?
3. Which **RAID items** (Risks, Actions, Issues, Decisions) or owners are slipping?

## Wireframe Layout

```text
+-----------------------------------------------------------------------+
| DELIVERY HQ: [PROJECT NAME]   |   OVERALL RAG: [AMBER]   |   NEXT: Thu |
+--------------------+--------------------+--------------------+---------+
| ON-TIME MILESTONES | OPEN HIGH RISKS    | DECISIONS NEEDED   | BUDGET  |
| 6 / 8 On Track     | 2 Red / 3 Amber    | 2 Waiting >4d      | 64% Used|
+--------------------+--------------------+--------------------+---------+
| DECISIONS & ESCALATIONS NEEDED FROM SPONSOR (TOP 3)                   |
| [RED] Approve vendor SOW extension ($18K) - Owner: VP Ops - Due: Thu  |
| [AMB] Confirm Phase 2 cutover window      - Owner: Client - Due: Fri  |
+-----------------------------------------------------------------------+
| FILTERABLE RAID LOG (RISKS / ACTIONS / ISSUES / DECISIONS)            |
| Filter: [All] [Red/Amber] [Overdue] [By Owner]   Search: [________]   |
| ID  | Type  | Summary & Impact       | Owner | Due   | RAG   | Next   |
| R04 | Risk  | API auth delay +5 days | Dev   | Dec 9 | Red   | Pair   |
+-----------------------------------------------------------------------+
```

## Required Inputs
- RAID / task CSV export from Jira, Asana, Smartsheet, Monday.com, or Excel (`05-sample-inputs/sample-project-raid.csv` included for instant testing)
- Latest weekly status notes or meeting transcript bullets
- Milestone dates vs baseline (`Target` vs `Forecast`)
