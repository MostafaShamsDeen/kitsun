# Kitsun

**All your AI tools in one window.** Kitsun is an open-source Windows desktop app that keeps every AI assistant you use (Claude, ChatGPT, Gemini, Perplexity, coding agents, local models) open side by side as tabs, each signed in to its own account, all running while you switch.

![Kitsun home screen: which assistant needs you, usage per account, and every AI as a tab](docs/screenshot.png)

<sub>Screenshot from the built-in preview, which runs on made-up demo data.</sub>

**Watch the 37-second tour:** [docs/kitsun-promo.mp4](docs/kitsun-promo.mp4)

## See it in action

| See which AI needs you | Usage left on every account |
|---|---|
| ![One list across every account, app and agent](docs/demo-home.gif) | ![5-hour and weekly limits, side by side](docs/demo-cards.gif) |
| **Search every past session** | **Add any AI in one click** |
| ![Search across all accounts from one box](docs/demo-search.gif) | ![Catalogue of about 50 tools with install detection](docs/demo-picker.gif) |
| **Frozen or crashed? Handled** | |
| ![Kitsun notices a stuck app and reopens it](docs/demo-health.gif) | |

## Why I built it

I work with AI all day across several accounts: one for work, one personal, one for a side business. Running them in browser tabs meant constant sign-in collisions, usage limits that arrived without warning, and assistants sitting idle for an hour because I missed that they were waiting for my answer. I wanted one place that shows, at a glance, which assistant is working, which one needs me, and how much usage each account has left, without giving up the official apps and their features.

## The problem it solves

People who work with AI all day juggle a dozen windows: several Claude accounts (work, personal, a client's), chat sites in browser tabs, coding assistants in terminals, local-model apps. Sign-ins collide, usage limits hit without warning, and it's easy to miss that an assistant finished or is waiting for an answer. Kitsun turns that into one window with one "Needs you" list.

## What it does

- **Docks the real desktop apps.** Each Claude account runs as its own copy of the official Claude app, docked inside Kitsun with separate sign-in, settings and history, so every account's usage stays separate.
- **Any AI website as a tab**, each with its own isolated sign-in, so two ChatGPT tabs can be two accounts.
- **Desktop apps and terminals as tabs:** VS Code, Cursor, LM Studio, and command-line agents like Codex or Gemini CLI, docked in their own panes.
- **Knows what each assistant is doing.** It shows which tab is working, finished, or waiting for permission, tracks usage windows per account, and lets you search past sessions across accounts.
- **Add an AI in one click** from a built-in catalogue of about 50 tools that detects what is already installed.
- Split view for two or three tabs, a tray mode that keeps everything running, and a fox mascot with one tail per open tab.

## Who it helps

Developers, researchers, creators and teams who use several AI tools and accounts every day and want them organised, separated and visible at a glance.

## Status

Working Windows app, used daily by its developer. Packaged with electron-packager (`npm run package`). Next on the roadmap: an "ask several AIs at once" compare view and headless runs.

## Built with

Electron, Node.js, Win32 window docking through koffi, xterm.js with node-pty for terminals, and the Node test runner.

```bash
npm install
npm start
```

Preview the interface in a normal browser, without installing anything: serve the repo root with any static server and open `/scripts/home-preview/`.

Developer notes: [docs/DEVELOPER-NOTES.md](docs/DEVELOPER-NOTES.md).
