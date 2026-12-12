<div align="center">
<img src="https://raw.githubusercontent.com/Chretienb/dizko/main/assets/dizko-logo-light.png" alt="dizko" width="110">
</div>

# dizko

An AI music collaboration platform where artists create, collaborate and release music together. It runs on iPhone, the web and desktop.

Website: https://dizko.ai
Web app: https://app.dizko.ai

I am a co-founder and work on the engineering.

## Why this repo has no code

dizko is a real product with paying users, so the source stays in a private repository. This page is a public overview of what it is, what I built, and the problems that were interesting to solve. The private code includes production data, payment handling, and work that belongs to the company and my co-founder, so it is not mine alone to publish, and that is the normal way commercial work lives on GitHub.

## What it is

Most music collaboration still happens by trading files back and forth over chat. dizko puts the whole thing in one place: a shared Studio where people record and arrange, communities where they gather, and the tools to release what they make. The same product works on a phone, in a browser, and on the desktop.

## What I worked on

I work across the whole product, from the database and sign-in to the audio features and the screens people actually use, and I handle the releases to the App Store and the web and desktop apps. A few of the harder pieces:

- A real audio engine on a phone, with low-latency recording, monitoring and playback that stays in time.
- Keeping one product consistent across iPhone, web and desktop without three separate codebases drifting apart.
- Security at the data layer, so every person only ever sees the projects and messages they are allowed to.
- Shipping continuously, with App Store releases, over-the-air updates, and a signed desktop app that updates itself.

On the infrastructure side, Cloudflare carries a lot of the weight. The apps and assets are served through it, and the live audio and video calls relay through Cloudflare's network so people in different places stay connected without a central bottleneck.

See it live at https://dizko.ai.
