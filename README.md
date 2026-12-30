# ADK Website

A bilingual website and installable app for the Allee der Kosmonauten 20
student dormitory in Berlin: dorm information, events with reminders, and
live laundry booking in one place. Built end-to-end (frontend, backend,
infrastructure) as a side project to pitch to the SSV, the dorm's student
self-administration.

## Live demo

[https://3-66-105-218.sslip.io](https://3-66-105-218.sslip.io)

This is an unofficial preview, not yet approved by the SSV. It runs on a
temporary `sslip.io` address for testing; a real domain will replace it
later.

## Overview

The site is meant to be the dorm's home on the web: a place to find out how
the dorm and the SSV work, who to contact, and what's going on. Two parts
are interactive: an events page with reminders, and a real-time laundry
booking system, so nobody has to walk down to the basement just to check
for a free machine.

It's an installable, offline-capable Progressive Web App in English and
German, designed to run on minimal, low-cost infrastructure.

| Page     | What's there                                                      |
| -------- | ----------------------------------------------------------------- |
| Home     | Welcome page                                                      |
| About    | What the SSV does, how to join, meetings and office hours         |
| Events   | Upcoming and past dorm events, with optional reminders            |
| Washing  | Live washer/dryer status, booking, and laundry room instructions  |
| Gallery  | Photo carousel (placeholder images for now)                       |
| Contacts | Info center, resident tutor, caretaker (placeholder data for now) |

## Features

### Events

- **Upcoming and past events** — upcoming events in a swipeable carousel,
  past ones in a separate list. Events are currently added directly in the
  database; there is no admin interface yet.
- **Reminders** — "Remind me" sends a push notification 30 minutes before
  an event starts, and can be switched off again.

### Laundry

- **Live washer/dryer status** — 5 washers and 3 dryers, each showing
  "available" or a live countdown, auto-refreshed across every viewer via
  polling.
- **QR-code check-in** — scanning a machine's QR code opens a timer dialog;
  starting a cycle records who started it and for how long.
- **Offline-first booking** — a booking made with no connectivity is queued
  in IndexedDB and synced automatically once back online (Background Sync
  API on Chromium, with a foreground-retry fallback on iOS Safari, which
  has no Background Sync support).
- **"Laundry done" notifications** — a push notification when the cycle
  you started has finished.
- **Broken-machine reports** — anyone can flag a machine as broken, with an
  optional reason, and mark it as fixed later. Starting a cycle clears the
  flag automatically.

There are no accounts: booking and reporting run on an honor system.

### Across the site

- **Installable PWA** — a manifest and a hand-written service worker that
  keeps visited pages and the last-known events and machine status available
  offline, with an install nudge for iOS, where push delivery requires an
  installed app.
- **Bilingual (EN/DE)** — locale-prefixed routing (`/en/...`, `/de/...`)
  backed by a lightweight, dependency-free i18n layer.
- **Light and dark mode**
- **No SEO/indexing** — intentionally excluded from search engines
  (`robots.txt`, `noindex` meta) while the project awaits official
  dormitory approval.

## Tech stack

**Frontend** — Next.js (App Router) on React 19 + TypeScript, statically
exported (`output: "export"`) and served without a Node runtime; CSS
Modules for styling; `react-modal`, `react-countdown`,
`@yudiel/react-qr-scanner`.

**PWA layer** — a custom service worker (no Workbox;
stale-while-revalidate for API data, network-first for pages and static
assets), Web Push + VAPID, IndexedDB for the offline write queue, and the
Background Sync API with a manual foreground-sync fallback for browsers that
lack it.

**Backend** — Node.js + Express + TypeScript, a REST API for devices and
events, and a polling job that sends push notifications for finished laundry
cycles and events about to start.

**Database** — PostgreSQL via Prisma ORM, with migrations and a seed
script for demo data.

**Tooling** — ESLint, TypeScript, Jest.

**Infrastructure** — Docker Compose (frontend, backend, Postgres, Caddy),
Caddy for automatic HTTPS via Let's Encrypt, a single AWS Lightsail
instance, and GitHub Actions CI/CD publishing to GitHub Container Registry.
