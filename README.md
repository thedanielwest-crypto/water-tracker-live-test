# 💧 Water Tracker

A simple, installable app that tracks your daily water intake and sends gentle reminders to stay hydrated. Built as a single-file vanilla HTML/JS app — **no build step required**.

## Features

- **Quick add** — log water with one tap (150 / 250 / 500 ml presets, or a custom amount)
- **Animated progress ring** showing intake vs. your daily goal
- **Adjustable daily goal** (defaults to 2000 ml)
- **Reminders** — opt-in nudges every 30 min – 3 hrs via browser notifications (falls back to on-screen toasts)
- **Undo** the last entry and **reset** the day
- **Automatic daily reset** — a fresh start each day, preferences preserved
- **Offline-first PWA** — installable to your home screen, works without a connection
- **Local-only data** — everything is stored in your browser's `localStorage`; nothing leaves your device

## Run it locally

Because the app registers a service worker, serve it over HTTP (opening `index.html` via `file://` won't register the worker). Any static server works:

```bash
# Python 3
python3 -m http.server 8000

# or Node
npx serve .
```

Then open <http://localhost:8000> in your browser.

> Tip: Notifications require a secure context (`https://` or `localhost`), so use `localhost` rather than a raw IP for testing reminders.

## Deploy

This repo is set up for **continuous deployment on Netlify** from the `main` branch — every push publishes automatically. No build command is needed; `netlify.toml` serves the repo root as a static site.

## Project structure

```
.
├── index.html         # The whole app: markup, styles, and logic
├── manifest.json      # PWA manifest (installability)
├── service-worker.js  # Offline caching
├── icon.svg           # App icon
├── netlify.toml       # Netlify static-hosting config
└── README.md
```

## Tech notes

- No dependencies, no framework, no bundler.
- State is a single object persisted to `localStorage` under `water-tracker-v1`.
- Reminders use the Web Notifications API with a `setInterval` scheduler while the app is open; if permission is unavailable, on-screen toasts are used instead.

---

Made with 💦 by WestWorks.
