# B2M2B2027

**Bratislava → Maribor → Bratislava by bike, 15–18 April 2027.**

A self-contained, interactive proposal page for a 4-day bike trip: route overview and cost estimate in a single `index.html`, no build step.

## Route

- **Day 1:** train Bratislava → Maribor
- **Cycling:** Maribor → Fürstenfeld → Wiener Neustadt → Bratislava

## Live page

https://matstanovsky.github.io/B2M2B2027/

## Accommodation vote

The page has a vote for each night (3 options per night, prices for 3 people, pros/cons, EN/SK).
There is no backend: votes live in [`votes.txt`](votes.txt), one per line:

```
night | option | name
maribor | mari-bor | Peter
```

A visitor picks places, types their name and taps **Send my votes**. The page shares or copies those
lines, they send them to the organiser, and the organiser pastes them into `votes.txt` and pushes.
Everyone then sees the names under each option. If a name votes twice for a night, the lower line wins.

## Install as an app

The page is a PWA (`manifest.webmanifest`, `sw.js`, `icons/`): on Android/desktop Chrome tap
**📲 Install app** in the header; on iPhone use Share → Add to Home Screen. It works offline with the last loaded data.
Bump `VERSION` in `sw.js` when you change the app files.

## Local preview

Serve the folder (e.g. `npx http-server .`) and open it; opening `index.html` directly works too, but votes and offline mode need http(s).
