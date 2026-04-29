# Tasks Planner — Full Documentation

**Version:** 1.0  
**File:** `Tasks Planner.html`  
**Last Updated:** 2025

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [Security & Passphrase System](#3-security--passphrase-system)
4. [State Management](#4-state-management)
5. [Tasks Tab](#5-tasks-tab)
6. [Reports Tab](#6-reports-tab)
7. [Weekly Planner Tab](#7-weekly-planner-tab)
8. [UI System](#8-ui-system)
9. [Data Model Reference](#9-data-model-reference)
10. [localStorage Schema](#10-localstorage-schema)
11. [Keyboard & Accessibility](#11-keyboard--accessibility)
12. [Print Support](#12-print-support)
13. [Extending Tasks Planner](#13-extending-Tasks Planner)
14. [Troubleshooting](#14-troubleshooting)

---

## 1. Overview

Tasks Planner is a zero-dependency, single-file web application for personal task management and weekly scheduling. It runs entirely in the browser — no server, no build step, no package manager.

### Design Goals

- **Self-contained:** The entire app is one `.html` file that can be emailed, shared, or stored anywhere.
- **Private by default:** All data stays in the browser's `localStorage`. Nothing is sent to any server.
- **Passphrase-protected:** A SHA-256 hashed passphrase gates access to the app on every load.
- **Persistent:** Data survives page refreshes and browser restarts via `localStorage`.
- **Accessible:** Modals are fully keyboard-navigable with focus trapping and ESC-to-close.

---

## 2. Architecture

Tasks Planner is structured as a single HTML file with three embedded sections:

```
index.html
├── <head>        — Google Fonts links, CSS variables, all component styles
├── <body>
│   ├── #lock-screen    — Passphrase entry UI (shown on load)
│   ├── #app            — Main app shell (hidden until unlocked)
│   │   ├── <nav>       — Tab navigation + theme toggle + lock button
│   │   └── <main>
│   │       ├── #tab-tasks      — Task list, search, filters
│   │       ├── #tab-reports    — Grouped summary tables
│   │       └── #tab-planner    — Weekly time-grid
│   ├── Modals          — Task, Confirm, Reset Status, Planner Entry
│   └── #toast-container — Notification toasts
└── <script>      — All application logic (vanilla JS, no frameworks)
```

### Key Design Decisions

**No frameworks.** The app uses vanilla JavaScript with direct DOM manipulation. This keeps the file size small, eliminates dependency rot, and means the app will continue to work in browsers for years without updates.

**Event delegation.** Task card buttons use inline `onclick` attributes referencing globally scoped functions (`openEditTask`, `confirmDeleteTask`). This avoids re-binding listeners on every render.

**Central render functions.** All UI updates flow through three root render functions: `renderTasks()`, `renderReports()`, `renderPlanner()`. No partial updates — each call re-renders its full section from state.

**CSS custom properties.** All colors, spacing, and typography values are defined as CSS variables on `:root` and `[data-theme="dark"]`. Theme switching is a single attribute toggle on `<html>`.

---

## 3. Security & Passphrase System

### How It Works

On every page load, the lock screen is shown. The user must enter the correct passphrase before the app becomes visible.

```
User enters passphrase
        ↓
hashPassphrase(input)  →  SHA-256 via Web Crypto API
        ↓
Compare hash to storedHash
        ↓
Match → set state.unlocked = true, show app
No match → show error message
```

### What Is Stored

| Location | Value |
|---|---|
| `localStorage` key `taskflow_hash` | SHA-256 hash of passphrase (if custom) |
| Memory (`state.unlocked`) | Boolean unlock state |
| **Never stored** | The plaintext passphrase |

The plaintext passphrase is never written to `localStorage`, cookies, or any persistent storage. It exists only in memory for the duration of the `hashPassphrase()` call.

### The `PASSPHRASE_HASH` Constant

Near the top of the `<script>` block:

```js
const PASSPHRASE_HASH = "a56a2e5a5b0c7a3b...";
```

This constant is a fallback. On first load, `initHash()` computes the SHA-256 of `"taskflow2024"` at runtime using the Web Crypto API, so the hardcoded string only matters if you replace it with a custom hash.

### Changing the Passphrase

1. Choose your new passphrase.
2. Compute its SHA-256 hash:
   - **Online:** Use a tool like [emn178.github.io/online-tools/sha256.html](https://emn178.github.io/online-tools/sha256.html) (enter passphrase, copy hex output)
   - **Terminal (Linux/Mac):** `echo -n "mynewpassphrase" | sha256sum`
   - **Terminal (Windows PowerShell):** `[System.BitConverter]::ToString([System.Security.Cryptography.SHA256]::Create().ComputeHash([System.Text.Encoding]::UTF8.GetBytes("mynewpassphrase"))).Replace("-","").ToLower()`
3. Open `index.html` in a text editor.
4. Replace the value of `PASSPHRASE_HASH` with your new hash.
5. Also update the `initHash()` function's `hashPassphrase('taskflow2024')` call to use your new passphrase, or the lock will silently compute the old hash on first run.

> **Tip:** The simplest approach is to clear `localStorage` (DevTools → Application → Storage → Clear Site Data) after changing the constant. The app will recompute from the constant on next load.

### The Lock Button

Clicking **Lock** in the nav bar:
- Sets `state.unlocked = false` in memory
- Hides `#app`, shows `#lock-screen`
- Does **not** clear `localStorage` (data is preserved)

---

## 4. State Management

All application data lives in a single global object:

```js
const state = {
  tasks: [],        // Array of task objects
  planner: [],      // Array of planner entry objects
  categories: [],   // Array of strings (user-managed)
  settings: {
    theme: 'light'  // 'light' | 'dark'
  },
  unlocked: false   // Session-only, never persisted
};
```

### Reading State

Always read directly from `state.*`. No getters or selectors.

### Writing State

1. Modify `state` directly (e.g., `state.tasks.push(newTask)`)
2. Call `saveState()` to persist to `localStorage`
3. Call the appropriate render function to update the UI

### Persistence

`saveState()` serializes `tasks`, `planner`, `categories`, and `settings` to JSON and writes to `localStorage` under the key `taskflow_state`. The `unlocked` flag is intentionally excluded.

`loadState()` reads and merges saved data into `state` on app initialization. It uses `try/catch` to handle storage failures gracefully.

---

## 5. Tasks Tab

### Adding a Task

Click **+ Add Task** to open the task modal. All fields except **Task Name** are optional.

### Task Fields

| Field | Type | Description |
|---|---|---|
| **Name** | Text | Required. The task title. |
| **Priority** | Select | High, Medium (default), Low |
| **Category** | Select + New | Choose from existing or add a new category |
| **Frequency** | Select | One-time, Daily, Weekly, Monthly |
| **Status** | Select | Not-Started, In-Progress, Completed, Cancelled |
| **Duration** | Number | Estimated time in minutes |
| **Comments** | Textarea | Free-form notes |
| **Frequency Notes** | Text | e.g. "Every Monday at 9am" |

### Dynamic Categories

The category field is a combo control:

1. The dropdown lists all existing categories from `state.categories`
2. Selecting **+ Add New Category** reveals an inline text input
3. Typing a name and clicking **Add** (or pressing Enter):
   - Validates the name is non-empty
   - Checks for case-insensitive duplicates
   - Adds to `state.categories`
   - Immediately updates all category dropdowns (task modal + filter bar)
   - Saves to `localStorage`

Categories persist across sessions and are shared across all tasks.

### Search & Filters

The search bar performs real-time, case-insensitive matching across all text fields: name, category, frequency, status, priority, comments, and frequency notes.

Filter dropdowns narrow results by single field values. All filters combine with AND logic (a task must match all active filters).

### Sort Options

| Option | Behavior |
|---|---|
| Updated | Most recently modified first (default) |
| Name | A → Z alphabetical |
| Priority | High → Medium → Low |
| Status | Not-Started → In-Progress → Completed → Cancelled |
| Duration | Longest first |
| Category | A → Z alphabetical |
| Frequency | A → Z alphabetical |

### Editing a Task

Click **Edit** on any task card to open the modal pre-filled with that task's data. Saving updates the task's `updatedAt` timestamp.

### Deleting a Task

Click **Delete** on any task card. A confirmation modal appears before any data is removed.

### Reset Status

Click **↺ Reset Status** to open the reset modal. Select a frequency (Daily, Weekly, or Monthly) and confirm. All tasks matching that frequency will have their `status` set back to `"Not-Started"`. Only `status` and `updatedAt` are modified — all other fields are preserved.

---

## 6. Reports Tab

### Grouping

Use the **Group By** dropdown to organize the report:

- **By Category** — Tasks grouped by their category value
- **By Frequency** — Tasks grouped by Daily / Weekly / Monthly / One-time
- **By Priority** — Tasks grouped by High / Medium / Low

Each group renders as a card containing:
- A table of all tasks in the group with status, priority, frequency, and duration
- A footer row showing total duration in minutes
- Per-status counts (only non-zero statuses shown)

### Printing

Click **🖨 Print** to trigger `window.print()`. The print stylesheet hides navigation, toolbars, and action buttons, and renders only the report content with clean black-on-white formatting.

---

## 7. Weekly Planner Tab

### Grid Structure

The planner renders a full Mon–Sunday grid covering 6:00 AM to 11:00 PM. Each row represents one hour (48px tall). Columns represent days of the week. Today's column header is highlighted in the accent color.

### Adding an Entry

- Click **+ Add Entry** in the section header, or
- Click any cell in the grid to open the modal pre-filled with that day and hour

### Entry Fields

| Field | Type | Description |
|---|---|---|
| **Title** | Text | Required. Displayed on the grid block. |
| **Day** | Select | Monday through Sunday |
| **Start Time** | Time | HH:MM format |
| **End Time** | Time | HH:MM format — must be after start time |
| **Notes** | Textarea | Optional free-form notes |

### Validation

- Title is required
- Both start and end time must be provided
- End time must be strictly after start time
- Overlapping entries are allowed (they render stacked)

### Visual Rendering

Each entry is rendered as an absolutely-positioned `div` overlaid on the grid. Position and height are calculated from the entry's `startTime` and `endTime` relative to the grid's origin (6:00 AM = top of grid):

```
topPx    = ((startMins - 360) / 60) × 48 + headerHeight
heightPx = ((endMins - startMins) / 60) × 48
```

Clicking an entry block opens the edit modal for that entry.

### Editing & Deleting

Open an entry by clicking its block on the grid. The modal includes a **Delete** button (only shown in edit mode) which triggers a confirmation prompt.

---

## 8. UI System

### Theme

The app uses a warm cream and ink color palette in light mode, and a dark ink palette in dark mode. All colors are defined as CSS custom properties and switch via a `data-theme="dark"` attribute on `<html>`.

### Modals

Four modals are used:

| Modal ID | Purpose |
|---|---|
| `#task-modal` | Add or edit a task |
| `#confirm-modal` | Generic destructive action confirmation |
| `#reset-modal` | Reset task status by frequency |
| `#planner-modal` | Add or edit a planner entry |

All modals:
- Animate in with a fade + slide transition
- Close on Escape key
- Close when clicking the overlay background
- Trap keyboard focus within the modal while open

### Toast Notifications

`showToast(message, type)` displays a non-blocking notification in the bottom-right corner. Types: `'success'`, `'error'`, `'info'`. Toasts auto-dismiss after 3.2 seconds.

### Empty States

Each tab renders a centered empty-state message when there is no data to display (no tasks, no planner entries, no report groups).

---

## 9. Data Model Reference

### Task Object

```js
{
  id: string,               // uid() — timestamp + random base36
  name: string,             // Required
  category: string,         // From state.categories, or empty string
  frequency: string,        // "One-time" | "Daily" | "Weekly" | "Monthly"
  status: string,           // "Not-Started" | "In-Progress" | "Completed" | "Cancelled"
  durationMinutes: number,  // Integer, 0 if not set
  priority: string,         // "High" | "Medium" | "Low"
  comments: string,         // Free text
  frequencyNotes: string,   // Free text
  createdAt: string,        // ISO 8601 timestamp
  updatedAt: string         // ISO 8601 timestamp
}
```

### Planner Entry Object

```js
{
  id: string,        // uid()
  title: string,     // Required
  day: number,       // 0=Monday … 6=Sunday
  startTime: string, // "HH:MM" (24-hour)
  endTime: string,   // "HH:MM" (24-hour), must be > startTime
  notes: string      // Optional free text
}
```

---

## 10. localStorage Schema

All data is stored under a single key:

**Key:** `taskflow_state`  
**Value:** JSON string

```json
{
  "tasks": [ ...task objects... ],
  "planner": [ ...planner entry objects... ],
  "categories": [ "Work", "Personal", "Health" ],
  "settings": {
    "theme": "light"
  }
}
```

**Optional key:** `taskflow_hash`  
**Value:** Hex SHA-256 string — only written if you change the passphrase programmatically (not currently exposed in the UI).

### Clearing Data

Open browser DevTools → Application tab → Local Storage → select your file's origin → delete the `taskflow_state` key.

---

## 11. Keyboard & Accessibility

| Key | Context | Action |
|---|---|---|
| `Enter` | Lock screen passphrase input | Attempt unlock |
| `Enter` | New category input | Save category |
| `Escape` | Any open modal | Close modal |
| `Tab` / `Shift+Tab` | Inside modal | Cycle through focusable elements (trapped) |

All interactive elements use native `<button>`, `<input>`, `<select>`, and `<textarea>` elements, ensuring full keyboard operability without custom ARIA roles.

Modals include `role="dialog"` and `aria-modal="true"` attributes. The modal title is linked via `aria-labelledby`.

---

## 12. Print Support

A `@media print` stylesheet is embedded in the `<style>` block. When `window.print()` is triggered from the Reports tab:

**Hidden in print output:**
- `<nav>` (top navigation bar)
- `.toolbar` (filter/search controls)
- `.task-actions` (Edit/Delete buttons on task cards)
- `.section-header .btn` (action buttons in section headers)
- `#toast-container`
- All modals
- Lock screen
- Nav action buttons

**Visible in print output:**
- All report group cards with their tables
- Clean black-on-white colors
- No box shadows

---

## 13. Extending TaskFlow

Because TaskFlow is a single self-contained file, extending it means editing the HTML file directly. Here are common extension points:

### Adding a New Task Field

1. Add the field to the task modal HTML (inside `#task-modal .modal-body`)
2. Add the field to the task object in `saveTask()` (both create and update paths)
3. Add the field to `openEditTask()` to pre-fill it in edit mode
4. Render it in the task card inside `renderTasks()`
5. Include it in the search haystack in `getFilteredSortedTasks()` if it's text

### Adding a New Filter

1. Add a `<select>` to the `.toolbar` in the Tasks tab
2. Add its `id` to the filter listener list in the `DOMContentLoaded` handler
3. Add a filter condition in `getFilteredSortedTasks()`

### Adding a New Sort Option

1. Add an `<option>` to the `#sort-by` select
2. Add a `case` for it in the `switch(sortBy)` block inside `getFilteredSortedTasks()`

### Adding a New Tab

1. Add a `<button class="nav-tab" data-tab="mytab">` to the `<nav>`
2. Add a `<div id="tab-mytab" class="tab-panel">` to `<main>`
3. Add a `if (tab === 'mytab') renderMyTab()` call in `switchTab()`
4. Implement `renderMyTab()`

### Adding Recurring Reminders

Tasks Planner does not currently support browser notifications. You could add them using the [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API) and compare task `frequency` + `frequencyNotes` against the current date/time on each load.

---

## 14. Troubleshooting

### "Incorrect passphrase" on the default passphrase

This can happen if `localStorage` contains a stale hash from a previous version.

**Fix:** Open DevTools → Application → Local Storage → delete the `taskflow_hash` key → refresh.

### Tasks / planner entries disappeared after refresh

`localStorage` may have been cleared by the browser (private/incognito mode clears storage on window close, and some browsers auto-clear storage under storage pressure).

**Prevention:** Export your data periodically by opening DevTools → Application → Local Storage → copy the value of `taskflow_state`.

### Planner entries appear in the wrong position

This can happen if the browser window is resized after the planner was rendered. The entries use absolute positioning relative to the grid, which is computed at render time.

**Fix:** Switch to another tab and switch back. The planner re-renders on tab activation, recalculating all positions from the current DOM layout.

### The app is blank / white screen after opening

Most likely a JavaScript error. Open DevTools (F12) → Console tab and check for errors. Common causes:

- Corrupted `localStorage` data (clear `taskflow_state` key)
- Browser too old to support Web Crypto API or CSS Grid (use a modern browser)
- File opened from a `file://` URL in a browser that restricts Web Crypto on `file://` origins (Chrome allows it; try Firefox if Chrome blocks it)

### localStorage is full

`localStorage` has a ~5MB limit per origin. If you have thousands of tasks with long comments, you may hit this limit. The app shows a toast notification when `saveState()` fails.

**Fix:** Export your data, delete old completed/cancelled tasks, and re-import.
