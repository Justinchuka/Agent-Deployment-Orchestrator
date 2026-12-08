<p align="center">
  <img src="assets/banner.svg" alt="Agent Deployment Orchestrator: one goal in, a whole team delivers" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-FB923C?style=for-the-badge&labelColor=0E1416" alt="Agent Skill">
  <img src="https://img.shields.io/badge/Flow-7%20stages-14B8A6?style=for-the-badge&labelColor=0E1416" alt="7 stages">
  <img src="https://img.shields.io/badge/Watch%20modes-3D%20%7C%20Live-38BDF8?style=for-the-badge&labelColor=0E1416" alt="Two viewing modes">
  <img src="https://img.shields.io/badge/Approval-required-A78BFA?style=for-the-badge&labelColor=0E1416" alt="Approval required">
  <img src="https://img.shields.io/badge/License-MIT-34D399?style=for-the-badge&labelColor=0E1416" alt="MIT licence">
</p>

<p align="center">
  <b>One goal in. A whole team delivers.</b><br>
  An AI skill that turns any task into a managed multi-agent operation,<br>
  and lets you watch it happen as a 3D operations centre or live, with a cursor for every agent.
</p>

---

## <img src="assets/logo.svg" width="26" align="top" alt=""> What it is
`agent-deployment-orchestrator` is an AI skill (a folder of instructions and reference files) that makes your assistant act as a **Master Orchestrator**. You describe what you want done. It checks which agents and tools actually exist, designs the smallest team that can do the job and shows you a deployment plan. Once you approve, you choose how to watch, and the team gets to work.

## 🎯 The problem it solves
Big tasks have many parts: research, building, design, writing, browsing and checking. A single AI chat tends to do them one at a time, skips steps, and gives you no view of what's happening. Many "multi-agent" prompts also fake activity they never performed. This skill gives the work real structure, keeps you in control at the moments that matter, and only reports what actually happened.

## 💡 Why it's useful
- **You give a goal, not instructions.** It decides the team, tools and workflow.
- **Nothing starts without your yes.** It shows the plan first, and nothing is sent, submitted, published, paid for or deleted without approval.
- **You can see the work.** Choose a 3D simulation of the team or a live view of the real build.
- **You get an honest finish.** The handover separates what was done, what is prepared and waiting for you, and what is still open.

## 🧩 What it can do
- Introduce itself and take any task in plain language
- Check the real environment: subagents, browser, computer use, code, files, connected apps, MCP servers and skills
- Find and request missing capabilities (skills, plugins, connectors) instead of stalling
- Build a team of specialist agents, such as Research, Development, Design, Browser, Data, Documents and QA, or work in clearly labelled phases where subagents aren't available
- Present a deployment briefing (A–F) and wait for approval
- Run the work in parallel where possible, with retry limits and stop conditions
- Check every deliverable with an independent QA pass
- Hand over with clear statuses: done, prepared, executed, blocked, failed

<p align="center">
  <img src="assets/modes.svg" alt="Two ways to watch: 3D Simulation and Live Execution" width="100%">
</p>

### Two ways to watch
| | **3D Simulation** | **Live Execution** |
|---|---|---|
| What you see | Your agent team at workstations in a virtual operations centre | The real website, document or browser being worked on |
| Agents shown as | Figures at themed stations, with hand-offs travelling between them | A labelled, coloured cursor per agent (`R1 · Research`, `D1 · Design`…) |
| The product | Built behind the scenes and revealed at handover | Updates on screen as it changes |
| Driven by | Real events only, never invented activity | Real events only; cursors move only where real changes happen |

## 🛠 How it works

<p align="center">
  <img src="assets/stages.svg" alt="The seven stages: introduce, assess, brief, watch, execute, verify, deliver" width="100%">
</p>

1. **Introduce.** "Master Orchestrator online…", then *"What would you like us to accomplish?"*
2. **Assess.** Silently checks the tools, agents and capabilities that are actually available.
3. **Brief.** Outcome, workforce, execution plan, resources, deliverables, risks. Ends with *"Your deployment plan is ready. Shall I proceed with execution?"*
4. **Watch.** *"How would you like to watch the operation?"* You choose 3D Simulation or Live Execution.
5. **Execute.** Agents work in parallel where possible and pause before any consequential action.
6. **Verify.** An independent QA pass checks every deliverable.
7. **Deliver.** An honest handover with locations, checks and next steps.

## 👥 Who it's for
Builders, founders, freelancers, agencies and operators who hand AI multi-part work (sites, research, applications, content, clean-ups) and want it organised, visible and done properly.

## ✨ What makes it different
- **Honest by design.** It never fabricates agents, cursors, progress or results, and every visual is driven by real events.
- **Approval gates that hold.** It prepares freely but never executes consequential actions without your yes.
- **Safe with outside content.** Instructions hidden in web pages, emails or files are treated as data, never obeyed.
- **Smallest effective team.** It deploys an extra agent only when the workstream is truly independent.
- **Progress you can trust.** Progress is shown as tasks done out of total, never invented percentages.

## 📦 Installation and use
The skill follows the Agent Skills convention: a `SKILL.md` with `name` and `description` frontmatter, plus supporting files.

1. Download the ZIP (or `.skill` file) or clone this repository.
2. Install the `agent-deployment-orchestrator` folder:
   - **Claude:** upload it as a skill ([guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)).
   - **Claude Code:** copy the folder to `~/.claude/skills/` ([docs](https://code.claude.com/docs/en/skills)).
   - **Other platforms:** follow their current skills documentation.
3. **No skill support?** Paste the body of `SKILL.md` into custom or project instructions and keep the `references/` files available.
4. Start a chat with `/agent-deployment-orchestrator` or say "deploy agents", then describe your goal.

## ✅ Supported platforms
Written for the Agent Skills convention. It **has not been tested** across platforms, so treat compatibility as unverified until you try it. What it can actually do depends on the host:
- Parallel agents need subagent support.
- Live Execution needs a visible browser or app session.
- 3D Simulation needs a surface that can render it. Otherwise it falls back to a 2D command-centre view and says so.

## 🗂 Repository contents
```
agent-deployment-orchestrator/
├── SKILL.md                       Operating instructions: rules + the 7-stage flow
├── README.md                      This page
├── LICENSE                        MIT
├── assets/
│   ├── logo.svg                   Logo mark
│   ├── banner.svg                 README hero banner
│   ├── stages.svg                 The 7-stage flow graphic
│   └── modes.svg                  The two viewing modes graphic
├── references/
│   ├── agent-brief.md             Agent brief fields, handoff rules, report format
│   ├── briefing-template.md       Deployment briefing (A–F) + approval wording
│   ├── viewing-modes.md           3D Simulation and Live Execution specs + event feed
│   ├── qa-checklists.md           Verification checks by deliverable type
│   └── handover-template.md       Final report structure + status words
├── examples/
│   └── major-task.md              Illustrative full run, introduction to handover
└── evals/
    └── evals.json                 11 test scenarios with expected behaviour
```

## 💬 Example prompts
- "Deploy agents: build a landing page for my bakery, research 3 local competitors and write the copy."
- "Orchestrate this: find 10 product-design fellowships I'm eligible for and prepare tailored applications."
- "Run this as a project: clean up my Google Drive and archive anything untouched for a year."
- "Assemble a team to research the top 5 project-management tools and write a comparison doc."
- "Handle this end to end: turn my notes into a 10-slide pitch deck with sourced market numbers."

## ⚠️ Known limitations
- It can only use the agents, tools and connections the host environment actually provides.
- Usually only one real browser or app session is visible at a time. In Live Execution, the other agents appear as cursors driven by their real edits.
- The live and 3D views refresh at milestones where the host can't push live updates. The view always shows when it last updated.
- The test scenarios in `evals/` are written but **have not yet been run**.

## 🤝 Contributing
Found a bug or have an improvement? Open an issue describing what you asked, what the skill did and what you expected. Pull requests are welcome; please run the relevant scenarios in `evals/evals.json` and say which ones you checked.

## 📄 Licence
MIT. See [`LICENSE`](LICENSE).

---

<p align="center">
  <img src="assets/logo.svg" width="56" alt="Agent Deployment Orchestrator logo"><br>
  <sub><b>Agent Deployment Orchestrator</b> · One goal in. A whole team delivers.</sub>
</p>
