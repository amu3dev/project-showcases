# Focus Galaxy

A local-first visual priority planner for people who think spatially. Focus Galaxy turns priorities into a galaxy so users can see what deserves attention now, then explore the tasks and notes associated with each priority.

**Try the web app:** [Live PWA](https://focus-galaxy.amu3dev.workers.dev/)

## Product screenshots

*Development QA captures with sample preset content.*

![Galaxy Genesis starter worlds](../assets/focus-galaxy/desktop-genesis.png)

![My Universe personalization](../assets/focus-galaxy/desktop-universe.png)

<img src="../assets/focus-galaxy/mobile-explorer.png" alt="Mobile task orbit explorer" width="300">

## Product

- Maps importance, urgency and effort to visual position, size and activity.
- Uses a deterministic 0–100 Focus Score, with a brief explanation.
- Supports 20 celestial designs, 9 editable starting worlds, and installable mobile and desktop use.
- Keeps core planning data in the browser; no AI service or account is needed for core functionality.

## Engineering

React, TypeScript, Vite, Tailwind CSS, Framer Motion, PWA, Cloudflare Workers/D1 (optional feedback).

## Verification

The documented browser regression run passed 19/19 cross-tab consistency and persistence checks. This result concerns that specific test suite, not user adoption or a claim that every test passed.

**Status:** publicly accessible pre-commercial web/PWA; no paid tier or commercial launch claimed. This repository documents the project only. The application source is maintained privately.
