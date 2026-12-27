# BellyDanceForUrAI

**AI needs a partner. Not a passenger.**

An interactive, bilingual satirical web experience about human judgment in the AI era. The project uses playful scenarios to encourage active participation, curiosity and verification rather than rubber-stamping AI outputs.

**Explore the development review:** [Live web experience](https://bellydanceforurai.amu3dev.workers.dev/)

## Product screenshots

*Rendered development-review captures, including English desktop and Arabic mobile experiences.*

![Human Approval Department on desktop](../assets/bellydanceforurai/english-desktop.png)

<img src="../assets/bellydanceforurai/arabic-mobile.png" alt="Human Approval Department in Arabic on mobile" width="300">

![Interactive scene gallery and gameplay captures](../assets/bellydanceforurai/interactive-scenes.jpg)

## Experience

- Six playable satirical scenes and an additional hidden workshop.
- English and Arabic, including right-to-left reading flow.
- Installable PWA with offline caching and reduced-motion support.

## Engineering

JavaScript, HTML/CSS, Service Workers, PWA, Cloudflare Workers. Modular scene, localization and responsive design systems.

## Verification

Documented build/package checks and browser smoke tests cover interaction, touch emulation, localization and responsive layouts. One scoped verification recorded no horizontal overflow at five viewport widths (320–1440 CSS px). These are browser checks, not physical-device or universal accessibility certification.

**Status:** public development-review build, not a claim of a commercial launch. This repository documents the project; source is maintained privately.
