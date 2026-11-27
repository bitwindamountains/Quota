# Quota

[![CI](https://github.com/bitwindamountains/Quota/actions/workflows/ci.yml/badge.svg)](https://github.com/bitwindamountains/Quota/actions/workflows/ci.yml)

A private dashboard for AI usage limits, reset windows and credit balances. Track Codex, Claude, ChatGPT, Cursor and other tools in one place, see the tightest limit and the next reset, and get an alarm when a window resets. It runs on your own computer only; nothing is hosted and there is no telemetry.

![Overview: the tightest limit, what needs attention, the next reset, and one card per tool](docs/images/overview.webp)

*Sample readings from the app's built-in demo.*

## Walkthrough

**1. Add a tool.** Choose the AI tool, name it, and track it by hand or automatically.

![Add source dialog](docs/images/add-source.webp)

**2. Record a reading.** Set each usage window by hand with its reset time, or let an automatic collector read it.

![Recording a reading with usage and reset time](docs/images/record-reading.webp)

**3. See every limit.** The overview (above) shows the tightest limit, what needs attention and the next reset, then one card per tool.

**4. Manage sources.** Reorder, pause, edit or remove the tools you track.

![Sources list with reorder, pause and edit controls](docs/images/sources.webp)

## Features

- **Manual tracking for any tool:** percentages, counts, balances, usage-only totals, budgets, "limit reached" and reset-only entries, several windows per tool
- **Automatic collectors (read-only):** Codex through its official CLI, a Claude Code subscription-window bridge, and API reporting for OpenRouter, OpenAI, Anthropic, Cursor, GitHub Copilot, Mistral and DeepSeek
- **Honest numbers:** unknowns stay unknown, a past reset shows "awaiting update" instead of inventing fresh capacity, and failed checks keep the last known value
- **Reset alarms** per window, an in-app reminder inbox, optional sound, desktop and email alerts
- **Dashboard tools:** filters, search (`/` or `Ctrl+K`), sorting by attention or next reset, compact view, light and dark theme
- **Installable local app (PWA)** with Windows start/stop shortcuts and optional start at sign-in
- **Local data:** SQLite with a versioned schema, retention, backup command and single-instance lock

## Security

- The server binds to `127.0.0.1` only and checks Host, Origin and Fetch Metadata, a custom request header, signed local sessions and CSRF tokens.
- API keys entered in the UI are encrypted with Windows DPAPI for the current user and stored outside the database. No endpoint ever returns a saved key.
- Collectors call only fixed provider addresses over HTTPS, with timeouts and cooldowns; a rate-limit cooldown survives restarts.
- Errors never echo raw provider responses or child-process output.

Details: [how every tool is tracked and how credentials are protected](docs/how-it-works-and-security.md).

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Node.js 24, Fastify 5, TypeScript, Zod, `node:sqlite` (no native addon) |
| Frontend | React 19, Vite 8, installable PWA |
| Email | Nodemailer (SMTP), optional |
| Tests | Vitest (90 unit tests) and Playwright end-to-end tests on a temporary database with no real keys |

## Run it locally

Requires Node.js 24 LTS and npm. Windows is the validated platform.

```sh
npm ci
npm run build
npm start
```

Open **http://127.0.0.1:4317**. Start with **Add source**, or **Explore the demo** to see sample readings without touching your real data. Stop the server with Ctrl+C; closing the browser tab doesn't stop it.

### Install as a local app (Windows)

```sh
npm.cmd run local:start          # then choose "Install app" in Edge or Chrome
npm.cmd run local:shortcuts      # desktop Start/Stop shortcuts
npm.cmd run local:autostart      # optional: start at sign-in (local:no-autostart removes it)
npm.cmd run local:stop
```

The installed app still needs the local server running. See [local PWA setup](docs/local-pwa.md).

### Reset alarms and email

Click **Set alarm** beside any known reset time. For email, set the `QUOTA_SMTP_*` variables in `.env` and restart. See [reset reminders](docs/reset-reminders.md).

## Development

```sh
npm run dev          # http://127.0.0.1:5173, proxied to the backend on 4317
npm run typecheck
npm run lint
npm run build          # some tests run the built scripts, so build first
npm test
npx playwright install chromium
npm run test:e2e
```

Unit tests cover arithmetic, provider parsing, time boundaries, persistence, backup and restore, retention, revisions, scheduler failures and HTTP security. Browser tests use a fresh temporary database on port 4320 and synthetic data.

## Documentation

- [User guide](docs/user-guide.md): connecting each automatic source, manual readings, configuration, backup and restore
- [Automatic collection and setup](docs/dynamic-collection.md), including the Claude Code bridge
- [How it works and security](docs/how-it-works-and-security.md)
- [Integrations](docs/integrations/README.md) and [validation notes](docs/validation.md)
- [Development notes](docs/dev-notes/): the original project plan, the usability review and the deployment readiness review
