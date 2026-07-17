<div align="center">

# 🌱 Namaa — Self-Growth Program

**A complete personal-development operating system that runs entirely in your browser.**
No account. No server. No build step. Your data never leaves your device.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Open_App-7C3AED?style=for-the-badge)](https://osamahamwy-debug.github.io/namaa-global/)
[![Built with Vanilla JS](https://img.shields.io/badge/Vanilla_JS-No_Framework-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#-built-with)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-10B981?style=for-the-badge)](#-built-with)
[![Bilingual](https://img.shields.io/badge/i18n-EN_%7C_AR_RTL-3B82F6?style=for-the-badge)](#-features)

[**🚀 Try it live**](https://osamahamwy-debug.github.io/namaa-global/) · [Features](#-features) · [Getting Started](#-getting-started) · [Architecture](#-architecture-notes)

<!--
  ADD A SCREENSHOT HERE.
  Easiest way: open an Issue in this repo, drag your PNG into the comment box,
  copy the generated URL, paste it below, then close the Issue without submitting.
  ![Namaa dashboard](https://user-images.githubusercontent.com/.../namaa.png)
-->

</div>

---

## 📖 About The Project

Most self-improvement apps ask you to create an account, sync your habits to someone else's
cloud, and pay a subscription to see your own data. **Namaa** takes the opposite position:
it is a single HTML file that you can open, host anywhere, or email to a friend — and every
byte of your data stays in your browser's local storage.

It grew out of a simple problem: tracking personal growth across *several* dimensions at once
— purpose, knowledge, skills, health, finances, relationships, mindset, leadership — usually
means juggling five different apps that don't talk to each other. Namaa puts all of them on
one timeline, in one file, with a proactive companion that suggests the *right* action for the
current moment instead of showing you another empty dashboard.

The app is fully bilingual (English / Arabic with proper RTL) and religion-neutral by design,
so it fits any community.

## 🛠️ Built With

| Layer | Choice | Why |
|---|---|---|
| **Core** | Vanilla JavaScript (ES5-compatible) | No framework tax, no build pipeline, runs forever |
| **Markup / Style** | HTML5 · CSS3 (Grid, Flexbox, custom properties) | Native theming + RTL without a CSS framework |
| **Persistence** | `localStorage` · `IndexedDB` | Fully client-side; no backend to breach |
| **Typography** | Google Fonts (Cairo, Tajawal, Amiri) | Arabic-first type that also reads well in English |
| **Icons** | Font Awesome 6 | Loaded via CDN |
| **Hosting** | GitHub Pages | Static, free, HTTPS by default |

> **Optional:** the code supports an external AI service (`window.AMBIENT_SERVICE`, FastAPI)
> for smarter suggestions and Web Push. Both are **disabled by default** — the app is fully
> functional without any backend.

## ✨ Features

- **🕐 Day Timeline** — 87 curated tasks across 8 life dimensions, with a live "next task"
  countdown and per-dimension filtering.
- **🎯 Goals Board** — big goals broken into monthly/weekly targets and measurable KPIs, each
  with a "why this matters" panel to keep motivation attached to purpose.
- **💰 Personal Accounts** — income & expenses, budgets with overspending alerts, debts &
  installments, a giving/donations wallet, financial goals, and a 10-currency picker.
- **🤖 Proactive Companion** — reads your rhythm on-device and surfaces **one** timely moment
  with an instant, concrete step, rather than a wall of notifications.
- **🧠 Behavior & Personality Analyzer** — derives Big-Five style insights from your own
  in-app activity, computed locally.
- **📓 Smart Notepad · 💬 Communication Hub · 📍 Location Wallet · 🚗 Car Dashboard**
- **📚 Tips Library** — 120 bilingual insights across 12 categories.
- **🌍 Bilingual & Themed** — one-click EN ⇄ AR with full RTL mirroring, plus light/dark modes.
- **🔒 Private by architecture** — there is no server, no telemetry, and no account. Clearing
  your browser storage deletes everything.

## 🚀 Getting Started

Namaa is a **single self-contained HTML file**. There is nothing to install, compile, or configure.

### Option 1 — Just use it

Open the [**live app**](https://osamahamwy-debug.github.io/namaa-global/). That's it.

### Option 2 — Run it locally

```bash
git clone https://github.com/osamahamwy-debug/namaa-global.git
cd namaa-global
```

Then open `index.html` in any modern browser — double-clicking it works.

> **Recommended:** serve it over HTTP instead of `file://`. Some browsers restrict
> `localStorage` and fonts on the `file://` protocol, which can make data look like it
> isn't saving.

```bash
# Python 3 (no install needed)
python -m http.server 8000

# or Node
npx serve .
```

Now visit **<http://localhost:8000>**.

### Requirements

Any modern browser (Chrome, Edge, Firefox, Safari). **No** Node, npm, database, or API key
required. An internet connection is only needed for fonts and icons on first load.

### Enabling the optional AI backend

The app runs standalone by default. To connect a companion service, uncomment near the
bottom of `index.html`:

```js
window.AMBIENT_SERVICE = 'https://your-api.example.com';
// window.PC_API_KEY   = 'YOUR_CLIENT_API_KEY';  // only if your server enforces one
```

## 🏗️ Architecture Notes

Everything ships as one file (~9,200 lines) — deliberately.

- **Self-contained by design.** Fonts and icons come from a CDN; the logo, notification sound,
  and ambient audio are inlined as base64. The file can be moved, emailed, or archived and it
  still works years later. The trade-off is an honest one: the page weighs ~4 MB, so the first
  load is slow on mobile networks. Splitting the audio out would cut it to ~700 KB.
- **Isolated modules.** Each feature is a self-executing IIFE with its own state and
  `localStorage` namespace (`agile_pa_*`, `agile_notes_*`, …), so modules can be added or
  removed without touching the rest.
- **Data keys are stable.** Storage keys are treated as a contract — renaming one would silently
  wipe an existing user's data, so they stay put even when labels change.

## 🗺️ Roadmap

- [ ] Extract inlined audio → drop page weight to ~700 KB
- [ ] Ship a real service worker + manifest for true offline / installable PWA
- [ ] Export & import a full backup as JSON
- [ ] Add more locales beyond EN / AR

## 📄 License & Usage

**© 2026 Osama Alhamwi — All rights reserved.**

This repository is public so the work can be viewed and evaluated. It is **not** open source:
no license is granted to use, copy, modify, redistribute, or sell this code or any part of it.

You are welcome to explore the [live app](https://osamahamwy-debug.github.io/namaa-global/)
and read the source. For commercial licensing or collaboration, please get in touch.

## 📬 Contact

**Osama Alhamwi** — AI Integration Specialist
📧 info@agilegroup.ai · 🌐 [Agile Group](https://agilegroup.ai)

Project link: <https://github.com/osamahamwy-debug/namaa-global>
