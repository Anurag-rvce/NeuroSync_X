# NeuroSync X

**Your Future. Your Control.**

NeuroSync X is a 22nd-century holographic productivity dashboard built with zero-dependency web technologies. It combines a configurable focus timer (**MindSync**) with a persistent task queue (**Smart Task Manager**) and a live system header (**HUD Telemetry**) inside a responsive, neon-accented glassmorphic interface.

---

## Purpose & Overview

NeuroSync X is designed to help you structure deep work sessions and manage actionable tasks in a single, distraction-free workspace. All state—including your task list and completed focus cycle count—is persisted locally in the browser via `localStorage`, requiring no backend, account, or build step.

---

## Key Features

### 1. HUD Telemetry (`hud-header`)
- **Brand Emblem & Identity**: Displays the animated rotating NeuroSync X emblem, title, and tagline.
- **Neural Link Status Pill**: Live indicator (`NEURAL LINK: ONLINE`) with a pulsing emerald beacon.
- **Live 24-Hour Digital Clock**: Updates every second in `HH:MM:SS` format using the local system time.

### 2. MindSync Focus Zone (`MODULE 01 // MINDSYNC`)
- **Session Duration Presets**: Four one-click protocols (`15m Sync`, `25m Deep`, `45m Sprint`, `60m Flow`) that update the timer duration and protocol subtitle (`Quick Sync Protocol`, `Deep Focus Protocol`, `Neural Sprint Protocol`, `Hyperflow Protocol`).
- **Circular Holographic Countdown Ring**: SVG progress ring with a cyan-to-blue-to-purple gradient (`#neonRingGrad`) that animates smoothly as time elapses.
- **Live Status Badge**: Reflects the current timer state (`STANDBY`, `SYNCING`, `PAUSED`, `COMPLETE`).
- **Web Audio Completion Chime**: Plays a four-note ascending sine-wave chime (`523.25 Hz`, `659.25 Hz`, `783.99 Hz`, `1046.5 Hz`) when a session reaches `00:00` (when permitted by browser audio policies).
- **Completed Neural Cycles Counter**: Tracks and persists the total number of finished focus sessions in `localStorage` under `neurosync_cycles`.

### 3. Smart Task Manager (`MODULE 02 // SMART TASK MANAGER`)
- **Mission Directive Input**: Add tasks up to 120 characters; new tasks appear at the top of the queue.
- **Completion Tracking & Progress Bar**: Displays a `X / Y DONE` badge alongside an animated gradient progress bar.
- **Filter Tabs**: Switch between `All`, `Pending`, and `Completed` views without losing tasks.
- **Per-Task Controls**: Toggle completion status (with strikethrough styling and `Pending` / `Done` state tags) or delete individual tasks.
- **Bulk Cleanup & Empty State**: Clear all completed tasks in one click and view a clean empty-state prompt when no tasks match the active filter.
- **Local Persistence**: Automatically saves and restores tasks via `localStorage` under `neurosync_tasks`.

---

## Project Folder Structure

```text
DoraProject/
├── index.html   # Semantic HTML5 layout, SVG timer ring, and Google Fonts links
├── style.css    # Holographic theme, CSS variables, animations, and responsive breakpoints
├── script.js    # HUD clock, MindSync timer logic, Web Audio chime, and Task Manager
├── app.png      # Project image asset
├── gg.png       # Project image asset
├── .gitignore   # Excludes dependencies, build artifacts, secrets, and OS/temp files
└── README.md    # Project documentation
```

---

## Tech Stack

- **HTML5**: Semantic structure, accessible ARIA attributes (`aria-live`, `role="tablist"`, `aria-label`), and inline SVG for the circular progress ring.
- **CSS3**: Custom properties (`:root` design tokens), Flexbox & CSS Grid layouts, `backdrop-filter` glassmorphism, keyframe animations, and responsive media queries (`<= 900px`, `<= 560px`, and `<= 420px`).
- **Vanilla JavaScript (ES6+)**: DOM manipulation, wall-clock timestamp timer (`Date.now()`), `localStorage` persistence with error guards, and the browser Web Audio API.
- **Typography**: `Orbitron` and `Space Grotesk` loaded via Google Fonts with system sans-serif fallbacks.
- **Frameworks / Build Tools**: None — 100% plain HTML, CSS, and JavaScript.

---

## Running Locally

Because NeuroSync X uses plain static files with no build step or dependencies, you can run it either directly in a browser or through a local HTTP server.

### Option 1: Direct File Open
1. Navigate to the `DoraProject` folder on your machine (`d:\FirstSem\DoraProject`).
2. Double-click `index.html` (or right-click → **Open with** → your preferred browser such as Chrome, Edge, or Firefox).
3. The dashboard will load immediately.

### Option 2: Local HTTP Server
Serving the folder over HTTP avoids any browser restrictions on local file origins:

1. Open a terminal in the project directory:
   ```bash
   cd d:\FirstSem\DoraProject
   ```
2. Start a lightweight static server using any available tool:
   - **Python 3**:
     ```bash
     python -m http.server 8080
     ```
   - **Node.js (`npx serve`)**:
     ```bash
     npx serve -p 8080
     ```
   - **VS Code Live Server**: Right-click `index.html` and select **Open with Live Server**.
3. Open your browser and visit `http://localhost:8080`.

---

## Usage Guide: Buttons & Controls

### MindSync Focus Zone
| Control | Action |
| :--- | :--- |
| **15m Sync** | Sets the timer to `15:00` (*Quick Sync Protocol*) and resets the current session to `STANDBY`. |
| **25m Deep** | Sets the timer to `25:00` (*Deep Focus Protocol*, active by default) and resets to `STANDBY`. |
| **45m Sprint** | Sets the timer to `45:00` (*Neural Sprint Protocol*) and resets to `STANDBY`. |
| **60m Flow** | Sets the timer to `60:00` (*Hyperflow Protocol*) and resets to `STANDBY`. |
| **Start Focus** | Starts (or resumes) the countdown, sets status to `SYNCING`, disables **Start Focus**, and enables **Pause**. |
| **Pause** | Pauses the active countdown, sets status to `PAUSED`, enables **Start Focus**, and disables **Pause**. |
| **Reset** | Stops the countdown, restores the currently selected preset duration, and sets status back to `STANDBY`. |

### Smart Task Manager
| Control | Action |
| :--- | :--- |
| **Task Input Field** | Type a task description (up to 120 characters). Press **Enter** or click **Add Task** to submit. |
| **Add Task** | Adds the entered directive to the top of the task list and saves it to `localStorage`. |
| **All / Pending / Completed** | Filters the visible task list to show all tasks, only unfinished tasks, or only completed tasks. |
| **Clear Completed** | Permanently removes all tasks marked as completed from the list and `localStorage`. |
| **Task Checkbox (`☐` / `✓`)** | Toggles an individual task between `Pending` and `Done` and updates the progress bar and `X / Y DONE` badge. |
| **Delete** | Permanently removes that specific task from the list and `localStorage`. |
