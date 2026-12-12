<div align="center">

# 🎵 dizko

**AI-powered music collaboration — create, collaborate and release music together.**
Shipping on **iOS · web · desktop**.

[Website](https://dizko.ai) &nbsp;·&nbsp; [Web app](https://app.dizko.ai) &nbsp;·&nbsp; App Store

*Co-founder & engineer — [Chretien Banza](https://github.com/Chretienb)*

</div>

> This is a **public overview / case study**. dizko is a commercial product, so the source lives in a private repository — this page describes what it is, what I built, and how it's put together, without the proprietary code.

---

## What it is

dizko is a platform for artists to make music *together*. Instead of trading files over chat, collaborators work in a shared space with an in-app **Studio**, communities, and real-time collaboration — then release the result. It runs natively on iPhone, in the browser, and on the desktop.

## What it does

- **Studio** — a mobile/desktop DAW: layered takes, stems, loops, effects, tempo, and export for use in professional tools.
- **Real-time collaboration** — multiple people around the same project; shared updates, comments, and calls.
- **Communities** — artist spaces with rooms, posts, supporters and group chats.
- **Native audio** — a dedicated audio engine for low-latency recording and playback, not just HTML audio.
- **Cross-platform, one product** — iPhone app, web app, and a signed desktop app, kept in sync.

## My role

Co-founder and engineer. I work across the whole stack — data model and auth, the API, the native audio and Studio features, and the interface — and I own releases to the App Store and the web and desktop apps.

## How it's built

| Layer | Tech |
|---|---|
| **iPhone** | React Native · Expo · a native audio engine |
| **Web & desktop** | Next.js / React · Electron (signed & notarized macOS app, auto-update) |
| **Backend** | Supabase (Postgres, Auth, Row-Level Security, realtime), Node services |
| **Real-time / calls** | WebSockets · LiveKit |
| **Infra** | CI/CD release pipelines, over-the-air mobile updates |

## Selected engineering problems

- **A real audio engine on a phone** — low-latency multitrack recording, monitoring and playback, with click-free scheduling.
- **Keeping one product consistent across three platforms** — shared data and auth, platform-appropriate UI.
- **Security at the data layer** — Row-Level Security so every user sees only what they should, enforced in the database, not just the client.
- **Shipping continuously** — App Store releases plus over-the-air updates, and a signed, auto-updating desktop app.

---

<div align="center">

See it live → **[dizko.ai](https://dizko.ai)** · **[app.dizko.ai](https://app.dizko.ai)**

</div>
