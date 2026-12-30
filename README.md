# Cossack Kin: Idle Village · Козацький хутір

[Українською](README.uk.md)

An atmospheric pixel-art idle game for mobile, made by one developer. You revive a Cossack settlement on the Dnipro: grow the household, send squads on raids, learn music and customs, meet the heroes of the Sich, and later move your kin from land to land.

**[▶ Play the web demo](https://oleg-baltarovych.github.io/Cossack-Kin/)** (it opens in Ukrainian; English is in the settings)

<p align="center"><img src="media/day.png" width="800" alt="One day in the village: sunrise, noon, golden hour, dusk, a moonlit night"></p>

<sub>A day in the village, 72 real frames from the game. In the game it lasts an hour.</sub>

> **Status: in development.** Android comes first, then iOS. This repository is a showcase: pictures, the design and a few source files. The full source is private; for a review, ask me for access here on GitHub.

## The game

<p align="center">
  <img src="media/ui-day.png" width="195" alt="The farm at noon">
  <img src="media/ui-night.png" width="195" alt="The Sich at night, Cossacks by the fire">
  <img src="media/ui-map.png" width="195" alt="The raid map">
  <img src="media/luh.png" width="195" alt="The second land at sunset">
</p>

- **A living village.** Villagers and Cossacks walk, work and rest; the wind turns the mill; windows and fires light the night.
- **Raids** of 5 minutes to 8 hours from a map of the land. The outcome is rolled once, at the start, and the odds are shown honestly.
- **Culture and heroes:** two culture trees, an otaman, a Kobzar and a Kharakternyk.
- **Two lands so far,** the second with a water mechanic of its own.
- **Seasons, weather and holidays** of the Ukrainian calendar.
- **Folk-style music and sounds,** synthesised in the browser with no audio files.
- **Fair monetization:** every ad is optional and shows its reward first. No banners and no forced ads.

<p align="center"><img src="media/seasons.png" width="804" alt="The same yard in spring, summer, autumn and winter"></p>

## How it is built

TypeScript (strict) · PixiJS v8 · React 19 · Vite · Capacitor · Vitest · Playwright · GitHub Actions. No backend.

```
content  every number: balance, story, quests, raids, lands
   ↓
core     pure rules: advance(state, now) → { state, events }
   ↓ events                          ↑ actions
render   PixiJS world       ui       React over the canvas
```

- **A pure, deterministic core.** The game rules know nothing of the DOM, the renderer or the clock. Time comes in as `now` and randomness from a seed kept in the save. Hours of absence are integrated analytically by the same code that runs online, so coming back after 8 hours costs one calculation.
- **Pixel art drawn by code.** Every sprite comes from a TypeScript generator with a fixed palette. Two builds give byte-identical atlases, and tests check size, palette and outline budgets.
- **One lighting model.** The world is drawn small, coloured through lookup tables for each time of day, lit by a map of the fires and windows, and scaled up by a whole number. A test reads the screenshot and fails if a single pixel leaves the grid.
- **Balance as a test.** Bots with three play styles play 60 days over 12 seeds, and the build fails when the pace leaves the design corridor.
- **Gates on every change:** about 4,600 unit tests, browser tests on 3 phone sizes, screenshot comparison, a budget for the start bundle, a strict content security policy and a secret scan.
- **Written decisions:** a full specification and 31 architecture decision records. Work is done with a team of AI agents (architect, developer, reviewers, QA) under those rules.

## Code samples

Copied unchanged from the project, so their imports point at files that are not here.

| File | What it shows |
|---|---|
| [`offline.ts`](samples/offline.ts) | Income while the player is away: caps, a clock set back or forward, raids that return on time |
| [`offline.test.ts`](samples/offline.test.ts) | Its tests: offline equals online |
| [`rng.ts`](samples/rng.ts) | Seeded randomness kept in the save, and choices that stay stable when content grows |
| [`pixel-grid.ts`](samples/pixel-grid.ts) | The check that every logical pixel reaches the screen as a whole block |
| [`wildflowers.ts`](samples/wildflowers.ts) | A sprite generator: poppies, daisies and sage swaying in five frames |

## Licence

All rights reserved, see [LICENSE](LICENSE). This is not open source: you may read it here, but not reuse the code, art, texts or name.
