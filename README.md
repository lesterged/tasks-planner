# Tasks Planner

> A self-contained, browser-based Task Management and Weekly Planner — no server, no dependencies, no installation.

---

## What is Tasks Planner?

Tasks Planner is a single HTML file that runs entirely in your browser. It gives you a private, offline-capable workspace to manage tasks, visualize productivity through reports, and plan your week on an interactive time-grid planner — all protected by a SHA-256 hashed passphrase.

---

## Quick Start

1. Download `index.html`
2. Open it in any modern browser (Chrome, Firefox, Safari, Edge)
3. Enter the default passphrase: **`taskflow2024`**
4. Start adding tasks and planning your week

No installation. No account. No internet required after the first load (Google Fonts are loaded remotely — the app works without them, just with a fallback font).

---

## Features at a Glance

| Feature | Details |
|---|---|
| **Passphrase Lock** | SHA-256 hashed, never stored in plaintext |
| **Tasks** | Add, edit, delete with full metadata |
| **Dynamic Categories** | Create categories on the fly from the task form |
| **Filters & Search** | Real-time search + filter by category, frequency, status, priority |
| **Sort** | Sort tasks by 7 different fields |
| **Reset Status** | Bulk-reset daily / weekly / monthly tasks to Not-Started |
| **Reports** | Group by category, frequency, or priority; print-ready |
| **Weekly Planner** | Visual Mon–Sun time-grid from 6am–11pm |
| **Dark Mode** | Toggle between cream and dark ink themes |
| **Persistence** | All data saved to `localStorage` automatically |

---

## Changing the Passphrase

1. Decide on your new passphrase
2. Generate its SHA-256 hash (use a tool like [sha256.online](https://emn178.github.io/online-tools/sha256.html) or run `echo -n "yourpassphrase" | sha256sum` in a terminal)
3. Open `taskflow.html` in a text editor
4. Find the constant near the top of the `<script>` block:
   ```js
   const PASSPHRASE_HASH = "...";
   ```
5. Replace the value with your new hash
6. Save the file

> **Note:** The hash stored in `localStorage` is also updated on first unlock. If you change the constant in the file, clear `localStorage` first or use a private/incognito window.

---

## Browser Compatibility

| Browser | Support |
|---|---|
| Chrome / Edge 90+ | ✅ Full |
| Firefox 90+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Opera 80+ | ✅ Full |
| Internet Explorer | ❌ Not supported |

Requires: `Web Crypto API`, `localStorage`, CSS Grid, CSS Custom Properties.

---

## Project Structure

```
index.html   ← The entire application (HTML + CSS + JS, single file)
README.md       ← This file
DOCUMENTATION.md ← Full technical and user documentation
LICENSE         ← MIT License
```

---

## License

MIT License — see [LICENSE](./LICENSE) for full terms.

---

## Contributing

This project is intentionally kept as a single self-contained file. If you'd like to propose changes:

1. Fork the repository (or copy the file)
2. Make your modifications
3. Test in at least two modern browsers
4. Submit a pull request with a clear description of what changed and why

---

## Acknowledgements

- Fonts: [Fraunces](https://fonts.google.com/specimen/Fraunces), [Instrument Sans](https://fonts.google.com/specimen/Instrument+Sans), [DM Mono](https://fonts.google.com/specimen/DM+Mono) via Google Fonts
- Crypto: [Web Crypto API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Crypto_API) (built into all modern browsers)
- Storage: [localStorage API](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) (built into all modern browsers)
