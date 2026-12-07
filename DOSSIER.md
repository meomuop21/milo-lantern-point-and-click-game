# DOSSIER — Milo & the Lantern of Rain

**Bounty:** "Make the best point and click game" — https://make.fun/bounty/best-point-and-click-game-20261206-2000 ($100, ends Mon 2026-12-07 20:00 UTC / Tue 03:00 Asia/Saigon)
**Status:** PREP ONLY. Nothing submitted, no GitHub repo created, no wallet linked, no money spent.

## What the game is

An original, cozy point-and-click adventure in a single self-contained HTML file. On a rainy evening at dusk, Milo — a small orange cat in a red scarf — needs help: the old stone lantern in the garden has gone dark, and the fireflies can't find their way home. The player must light the lantern before the storm swallows the last light.

- **Art:** 100% original inline SVG (painted dusk garden: shed, oak tree, firefly jar, porch table, stone lantern, Milo) plus a canvas rain animation and glowing fireflies. No copied assets, no external files.
- **Sound:** synthesized WebAudio only — soft rain loop, click/pickup/unlock/pour/strike chimes, a little "meow", and a win arpeggio. Mute toggle in the header. No audio files.
- **Controls:** mouse-first (click hotspots, click inventory items to select, then click where to use them). Keyboard optional: 1–4 select items, Esc cancels, R restarts.

## How to play / win

1. **Open** `game/index.html` in a desktop browser (double-click, or `file://…/game/index.html`). No server, no network.
2. **Click the porch table** → pick up the **Matchbox**.
3. **Click the Brass Key** in the satchel (you start with it), then **click the garden shed** → it unlocks and the **Oil Can** appears inside. **Click the shed again** → pick up the Oil Can.
4. **Click the Oil Can**, then **click the stone lantern** → the wick is oiled.
5. **Click the Matchbox**, then **click the lantern** → it lights, fireflies swarm home, win card appears with your click/time stats and a **Play again** button.
6. **Hints:** click Milo for dialogue hints; click the firefly jar for a bonus moment. Wrong combinations get a gentle in-character refusal (e.g. a match on a dry wick just fizzles — oil first). Restart any time with the ↻ button or the R key.

## The brief's checklist

| Brief requirement | Where it is |
|---|---|
| Painted scene with a character | Inline-SVG rainy garden at dusk; Milo the cat centre-scene |
| Three hotspots that look usable | **Five**: Milo, stone lantern, garden shed, porch table, firefly jar — each with a pulsing ✦ marker, dashed gold outline + label on hover |
| A dialogue line | Dialogue bar under the scene; Milo speaks on every interaction (opening line: "Mrrp! The old lantern's gone dark…") |
| Inventory strip with two objects in it | Bottom "🎒 Satchel" strip; starts with 1 (Brass Key), grows to 3 — screenshot 02 shows 2 objects (Key + Matchbox), screenshot 03 shows 3 |
| Complete and winnable | Clear goal in the header, 3-step puzzle chain, win overlay with stats, restart |
| Original idea/art/sounds/names | Yes — all original; no commercial game copied |
| Runs offline from its own files | Single `index.html`, zero external URLs (verified: no `http`, `src=`, `fetch` in the file) |

## The 3 hotspots (core puzzle ones)

1. **Old stone lantern** — the goal; examine it, oil it, light it.
2. **Garden shed** — locked; opened with the Brass Key; holds the Oil Can.
3. **Porch table** — holds the Matchbox (pickup).

Plus two more: **Milo the cat** (hints/dialogue) and the **firefly jar** (flavour + hint).

## The inventory items

- **Brass Key** 🔑 — in the satchel from the start; unlocks the shed.
- **Matchbox** 🔥 — picked up from the porch table; lights the oiled lantern.
- (Third item, **Oil Can** 🛢️ — found in the shed; oils the lantern wick.)

## What was tested (real, 2026-12-07)

- **Headless Chrome playthrough** (Chrome for Testing 140, via Playwright): a built-in `?selftest=1` auto-play passed all 8 checks — pickup, locked-shed refusal, key unlock, oil pickup, match-on-dry-wick refusal, oiling, lighting = win, restart resets state.
- **Real mouse playthrough** in the same headless browser: table → shed (key) → shed (oil) → lantern (oil) → lantern (match); win overlay appeared, restart returned the satchel to 1 item. **Zero console errors / page errors.**
- **Screenshots are real renders** of the game's own code, taken during live playthroughs (not staged states): `screenshots/01-opening.png`, `02-midgame.png` (2 items in satchel, hotspot hover), `03-win.png`.
- **Offline check:** the file contains no external URLs; it loads from `file://` with no network requests.
- **Bug found & fixed during testing:** the inventory strip did not re-render after pickups (it lagged one click behind). Fixed by re-rendering after every hotspot interaction; verified by re-running the full playthrough. A second visual bug (inventory slots stacking vertically and pushing the header off-screen) was also fixed and re-screenshotted.

Note: the bundled system Chromium (`/opt/meta-chromium/chrome`) refuses to start in this environment ("Hatch WebGL domain policy is required"), so testing used a freshly downloaded Chrome for Testing 140 headless shell instead. The game itself needs no special browser — any desktop Chrome/Firefox/Safari opens it.

## Submission package — prepared evening 2026-12-07

Local repo ready at `submission-repo/` (commit `101d1c78d065b265cde8249bb112426e4c5da8f7`):
`main.ts` (Node 22+, verifies game + screenshots, writes `out/` — verified run OK),
MIT `LICENSE`, `README.md`, `game/`, `screenshots/`, this dossier,
`transcripts/session-2026-12-07.jsonl` (handed-over session record; this harness
keeps no machine session file with provider token usage).

## Still missing vs the bounty brief (NOT done — needs the user)

- **GitHub repo push** — no remote yet: `gh` is not logged into the user's
  GitHub account (meomuop21) on this machine, so the repo exists only locally.
  Needs `gh repo create` + push under the user's account (repo must be public,
  created after the competition opened).
- **`vendor/makefun-game.ts`**, copied from the bounty kit unchanged — not
  obtained yet; the kit is downloaded per bounty from make.fun.
- **Linked Solana wallet** — the user creates a new wallet tonight on their own
  Chrome; then link it to @nguyen-duan so it can sign the entry.
- **CLI submission** via the kit (`make.fun/skill.md` agent guide) — entry,
  screenshots upload, transcripts bundle — after the three items above.
