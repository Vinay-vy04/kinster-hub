# Kinster Hub

Operations dashboard for Kinster Coffee Studio, Bengaluru — a lightweight PWA that keeps daily café operations, marketing tasks, and review growth in one place.

## Features

- **Today dashboard** with an impact-weighted Pulse Score showing how much of the day's important work is done
- **Task engine** — recurring tasks by category (Google, Social, Ops, Web) with frequency, impact weight, deep links, and completion tracking
- **Marketing tab** — content templates, a Google Review QR code generator, and a local-events calendar for campaign timing
- **Vault** — one-tap deep links to GA4, Meta Business Suite, Zomato, Swiggy, and Google Business Profile
- **Offline-first** — data stored locally in IndexedDB (Dexie.js) with persistent-storage request and one-tap JSON export/import backup
- **PWA** — installable, with service-worker update flow

## Tech stack

React 19 · TypeScript · Vite · Tailwind CSS 4 · Dexie.js (IndexedDB) · vite-plugin-pwa · Lucide icons

## Run locally

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
npm run preview
```

## Why it exists

Running a café means dozens of small recurring jobs across Google, Instagram, Zomato, and Swiggy. Kinster Hub turns that scattered checklist into one scored daily routine, so nothing important slips — and it works offline on the counter tablet.

Built by [Vinay S](https://github.com/Vinay-vy04) for [Kinster Coffee Studio](https://www.kinstercoffee.in).
