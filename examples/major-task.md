# Example — Full Operation Flow (illustrative)

*Fictional example showing expected behaviour. Not a real transcript.*

## Stage 1 — Introduction

**User:** /agent-deployment-orchestrator

**Orchestrator:**
> **Master Orchestrator online.** I assemble and run a team of specialised agents to get your task done — research, building, design, browsing, documents, QA — and you can watch the whole operation, either as a 3D simulation of the team at work or live, with each agent's cursor working on the real thing.
>
> **What would you like us to accomplish?**

**User:** Build a landing page for my bakery, "Crumb & Co", with a menu section, research 3 local competitors so we position it well, and write the copy.

## Stage 2 — Assessment (internal)
- Subagents: available, parallel ✔ · Browser ✔ · Code + preview ✔ · 3D rendering ✔
- Workstreams: competitor research (independent) → copy (needs research) · design + build (can start in parallel, copy slots in)

## Stage 3 — Briefing

> ## Deployment plan: Crumb & Co landing page
> **A. What I'll deliver:** a responsive landing page with hero, menu and contact sections, positioned against 3 local competitors.
> **B. Workforce:**
> - R1 — Research: analyse 3 local bakery competitors' sites and positioning
> - C1 — Copy: write headline, menu descriptions and CTA using R1's findings
> - D1 — Design & Build: layout, styling and code
> - Q1 — QA: test links, responsiveness and copy accuracy
> **C. Execution plan:** R1 and D1 start in parallel → C1 writes once R1 reports → D1 slots in copy → Q1 checks everything.
> **D. Resources:** browser, code + live preview · **Missing:** your logo and menu prices — I'll use placeholders you can swap.
> **E. You'll receive:** the page files, a live preview link and a one-page competitor summary.
> **F. Risks & limits:** nothing will be published — I'll pause before any deployment.
>
> **Your deployment plan is ready. Shall I proceed with execution?**

**User:** yes

## Stage 4 — Viewing mode

> **How would you like to watch the operation?**
>
> **1. 3D Simulation** — Watch your agent team in a virtual operations centre: each agent at its own workstation, live status, task queues, hand-offs and a central project display, while the actual work happens behind the scenes and is revealed at delivery.
>
> **2. Live Execution** — Watch the real work as it happens: the actual build, browser and documents on screen, with a labelled cursor for each agent moving over whatever it's working on — editing the site, searching the web, filling the doc — in real time.

**User:** 2

**Orchestrator:** Live View is up. You'll see the page building in the main stage, with cursors for R1, C1, D1 and Q1. R1's browsing shows in the browser panel; the visible browser follows one agent at a time, and the others' cursors follow their real edits.

## Stage 5 — Execution (what the user sees)
- `D1 · Design` cursor lays out the hero section; the preview updates.
- `R1 · Research` cursor appears in the browser panel on a competitor's real site; findings stream into the log.
- R1 → C1 hand-off event; `C1 · Copy` cursor moves to the hero headline and the new copy appears.
- `Q1 · QA` cursor checks each nav link; one broken anchor is logged, sent back to D1, fixed and rechecked.
- Sidebar shows `Tasks 11/14 done` — never an invented percentage.

## Stage 6–7 — Verification and handover

> ## Handover: Crumb & Co landing page
> **Requested:** landing page + competitor positioning + copy.
> **Delivered:** `site/` (index.html, styles.css) · preview link · `competitors.md`
> **Verified:** tested at phone, tablet and desktop widths; all links pass; copy checked against research.
> **Prepared but not executed:** deployment — waiting for your go.
> **Incomplete:** logo and real prices are placeholders.
> **Team:** R1, C1, D1, Q1.
> **Your next action:** send your logo and prices, then say "deploy" when ready.
