# Starfall Duel （星潮牌局）

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/hn089350-gif/starfall-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/hn089350-gif/starfall-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

Entered in the make.fun bounty [Make the best card game](https://make.fun/bounty/best-card-game-20261218-0000).

An original single-player card game that runs offline in a desktop browser
from its own static files. No network requests, no external assets: art is
CSS/SVG, sound is synthesized with WebAudio.

## How to play

Open `game/index.html` in a desktop browser (double-click the file), or run
the entrypoint and open the copy it writes:

```sh
node main.ts        # Node 22.18 or later; copies game/ to out/
# then open out/index.html
```

Demo screens for screenshots: append `?screen=battle`, `?screen=victory`,
or `?screen=defeat` to the page address.

## Rules

- You are the Starport Pilot (30 life) against the Tide Warden (34 life).
- Each turn you have 3 energy. Click a card or press 1–6 to play it;
  Space/Enter ends the turn; R restarts.
- The Warden's barrier changes element every turn: Tide beats Flame,
  Flame beats Forest, Forest beats Tide. A countering attack deals +50%
  damage; Star cards always deal +2.
- The Warden's next intent (attack / heavy attack / shield / heal) is
  shown in advance, so you decide when to race and when to hold shield
  and healing cards.
- A 26-card deck of 12 card types: attacks, shields, healing, card draw,
  and energy gain, including 2 rare cards. Score and both life totals
  stay visible throughout; win and loss screens close the match.

## Presentation

Layered parallax starfield with nebula and shooting stars, badge-style
portraits with rotating halos, ornate double-bordered cards with corner
ornaments, element badges and a light-sweep finish (gold borders on rare
cards), 3D card thickness and hover tilt, play/hit/shield/heal animations,
and distinct synthesized sound effects with an on/off toggle.

## Repository layout

- `main.ts` — Node 22 entrypoint; copies `game/` to `out/`
- `game/index.html` — the whole game (single HTML/CSS/JS file)
- `screenshots/` — title / battle / victory / defeat screens
- `LICENSE` — MIT

## Notes

- Verified 2026-12-18: JS syntax check passes; a local DOM-stub simulation
  plays a full match to a win with no errors; `game/index.html` contains
  no external URLs or network requests.
- The four images in `screenshots/` are currently renders produced locally
  from the game's interface and data, not browser captures. They must be
  replaced with real browser screenshots before submitting to a contest.
