<div align="center">
<img src="https://raw.githubusercontent.com/Chretienb/dizko/main/assets/dizko-logo-light.png" alt="dizko" width="110">
</div>

# dizko

An AI music collaboration platform where artists create, collaborate and release music together. It runs on iPhone, the web and desktop.

Website: https://dizko.ai
Web app: https://app.dizko.ai
App Store: https://apps.apple.com/us/app/dizko-music-maker-collab/id6828260557

I am a co-founder and work on the engineering.

## Why this repo has no code

dizko is a real product with paying users, so the source stays in a private repository. This page is a public overview of what it is, what I built, and the problems that were interesting to solve. The private code includes production data, payment handling, and work that belongs to the company and my co-founder, so it is not mine alone to publish, and that is the normal way commercial work lives on GitHub.

## What it is

Most music collaboration still happens by trading files back and forth over chat. dizko puts the whole thing in one place: a shared Studio where people record and arrange, communities where they gather, and the tools to release what they make. The same product works on a phone, in a browser, and on the desktop.

## What I worked on

I work across the whole product, from the database and sign-in to the audio features and the screens people actually use, and I handle the releases to the App Store and the web and desktop apps. A few of the harder pieces:

- A Studio with low-latency recording, monitoring and playback that stays in time, built on the Web Audio API with native audio work underneath where it needs to be faster.
- One product across iPhone, web and desktop from a single web codebase, wrapped with Capacitor on mobile and Electron on the desktop, so the three never drift apart.
- Security at the data layer, so every person only ever sees the projects and messages they are allowed to.
- The AI pieces: stems get separated, named and analysed automatically, with the heavy work handled by background workers rather than blocking the app.

On the infrastructure side, every stem and every render is stored on Cloudflare R2, which keeps file delivery fast wherever someone is. The realtime data and sign-in sit on Supabase, live video sessions run over LiveKit, and the API and the audio workers run as separate services so a slow job never freezes the app.

See it live at https://dizko.ai.
