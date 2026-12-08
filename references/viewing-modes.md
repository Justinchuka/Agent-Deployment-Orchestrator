# Viewing Modes

Read this after the user picks a mode (Stage 4), before execution starts.

Both modes are **views of real execution**. Every station, cursor, status and log line comes from an actual event in the project state. Nothing moves unless real work is happening.

## Shared foundation: the event feed

Before execution, set up one event log the view reads from. Each real action appends an event:

```
{ "t": "<timestamp>", "agent": "R1", "type": "start|edit|visit|search|create|done|blocked|handoff",
  "target": "<file, URL, section or element>", "detail": "<short description>" }
```

Agents and phases report into this log. The view renders it. If an event didn't happen, it isn't in the log, so it isn't on screen.

---

## Mode 1 — 3D Simulation

The user watches the **team**, not the product. The actual deliverable is built behind the scenes and revealed at handover.

### Build
A self-contained interactive page (Three.js or equivalent), published or opened where the user can see it, containing:

- **Central command centre** — project name, objective, current phase, progress as **tasks done / total**, last-update time.
- **One workstation per agent** (or per phase if working without subagents), themed by speciality: research desk with screens of sources, engineering bench, design board, browser station, document desk, QA lab.
- **Agent figures** at each station with name, speciality and current assignment above them.
- **Live state per station:** idle · working · blocked · done (station lights/colour change accordingly).
- **Task queues** beside each station.
- **Hand-off indicators** — a visible packet/beam travels between stations when one agent's output feeds another (a real `handoff` event).
- **Completed stations** dim and show a check mark.
- **Activity ticker** along the bottom streaming the real event log.
- Camera: orbit/zoom, plus click a station to focus it and see its recent events.

### Updating
Update the scene whenever new events land. If the environment can't push live updates, refresh it at every milestone and show the last-update time clearly.

### Fallback
If 3D can't render here, build the same layout as a 2D animated command-centre dashboard and say so in one line.

---

## Mode 2 — Live Execution

The user watches the **real work** as it happens, with a labelled cursor for each agent.

### Build a Live View with three parts

1. **Main stage — the real thing being built.** A live preview of the actual deliverable: the website/app running in a preview, the document as it's written, the spreadsheet as it fills. Reload it as files change.
2. **Agent cursors.** Each agent has its own coloured cursor with a name tag (e.g. `D1 · Design`, `B1 · Browser`). When an agent edits something, its cursor moves to that exact element/section on the main stage and highlights what changed. Several cursors can be on screen at once when agents work in parallel.
3. **Browser panel.** When an agent searches or browses, show the real pages it visits — via the actual browser session (built-in browser or Chrome) where available, otherwise as live cards of the real URL, page title and extracted content — with that agent's cursor on it.

Plus a slim sidebar: agent list with current task and status, and the streaming event log.

### Use real interfaces wherever they exist
- **Browser work** → drive it in the visible browser (built-in browser or Claude in Chrome) so the user sees real navigation.
- **Desktop apps** → computer use, where available, so the user sees the real app.
- **Code / files** → the live preview on the main stage reflects the actual files.

### Honest limits (say once, at setup, in one line)
Usually only one real browser or computer session is visible at a time. Agents running in the background still appear on the Live View: their cursors move to the real elements they actually changed, driven by their real events. Never show a cursor moving where no real change happened, and never type fake text.

### Fallback
If no live preview is possible for this kind of task, show the Live View with the event log, browser panel and agent cursors over the latest saved version of the deliverable, updated at each change.

---

## Switching modes
The user can switch at any time. Acknowledge in one line, build the other view from the same event log, and continue — never restart work.

## Rules for both modes
- Progress is always **tasks done / total**. No invented percentages, no self-moving progress bars.
- Status words match agent reports exactly; "verified" only after QA.
- Idle agents look idle.
- Show the last-update time.
