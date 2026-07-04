# Root — Turn Guide

A minimalist, offline turn guide for the board game **Root** (base game). It walks *your*
turn through each phase (Birdsong → Daylight → Evening) so you can focus on your own game
without policing the table. Built as a single self-contained `index.html` — no server, no
install, works offline, and auto-saves your game to `localStorage`.

## Use it

Open `index.html` in any browser. On a phone, open it in Safari/Chrome and use
**Add to Home Screen** to run it like an app.

To try it locally with a server:

```
python3 -m http.server 4599
# then open http://localhost:4599/index.html
```

## Features

- **Setup** — 2–4 players, assign each a faction (no duplicates), reorder to match turn order.
- **Per-turn guide** for all four base factions with the actions and easy-to-forget reminders:
  - **Marquise de Cat** — wood placement, the 3 Daylight actions, "Recruit only once", Field Hospitals.
  - **Eyrie Dynasties** — interactive **Decree tracker**: leader/Vizier seeding, 1–2 card adds
    per Birdsong (enforces the one-bird limit), a resolve checklist, and a **Turmoil** button
    that computes the VP loss, purges, deposes the leader, and jumps to Evening.
  - **Woodland Alliance** — Revolt/Spread Sympathy, Mobilize/Train, officer-based Evening ops, Outrage.
  - **Vagabond** — Refresh/Slip, item-exhaustion actions, rest/satchel/draw, relationships.
- **Scoreboard** with quick VP +/− for every player, round counter, and phase stepper.

## Scope

It's a personal turn coach — it does **not** track opponents' pieces or validate the board.
Exact scoring/draw-bonus numbers still come from your player board. Base game only.

Rules cross-checked against the [Law of Root](https://www.therootdatabase.com/).
