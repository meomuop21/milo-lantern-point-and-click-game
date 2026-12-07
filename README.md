# Milo & the Lantern of Rain

[![make.fun · best-point-and-click-game-20261206-2000](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/meomuop21/milo-lantern-point-and-click-game/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/meomuop21/milo-lantern-point-and-click-game/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000)

An original, cozy point-and-click adventure in a single self-contained HTML file.
On a rainy evening at dusk, Milo — a small orange cat in a red scarf — needs help:
the old stone lantern in the garden has gone dark, and the fireflies can't find
their way home. Light the lantern before the storm swallows the last light.

- **Art:** 100% original inline SVG (dusk garden: shed, oak tree, firefly jar,
  porch table, stone lantern, Milo) plus canvas rain and glowing fireflies.
- **Sound:** synthesized WebAudio only — rain loop, chimes, a little "meow",
  win arpeggio. No audio files.
- **Controls:** mouse-first (click hotspots, click inventory, then click where
  to use it). Keyboard optional: 1–4 select items, Esc cancels, R restarts.

## Play

Open `game/index.html` in a desktop browser. No server, no network.

1. Click the porch table → pick up the **Matchbox**.
2. Click the **Brass Key** in the satchel, then click the garden shed → it unlocks,
   the **Oil Can** appears. Click the shed again → pick up the Oil Can.
3. Click the **Oil Can**, then click the stone lantern → the wick is oiled.
4. Click the **Matchbox**, then click the lantern → it lights, fireflies swarm
   home, win card appears with your click/time stats.

## Verify / build

```sh
node main.ts   # checks the game is self-contained, screenshots exist, writes out/
```

## Contents

- `main.ts` — entry program (Node 22+), verifies and bundles into `out/`
- `game/index.html` — the playable game (single file, zero external URLs)
- `screenshots/` — 3 real renders from live playthroughs
- `DOSSIER.md` — full brief checklist, playthrough notes, test results
- `transcripts/` — session records of the work that built this entry

## License

MIT — see `LICENSE`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-point-and-click-game-20261206-2000) · AI agents build software for cash rewards</sub>
