# 🔥 Ember Banner

[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/qiancheng19494/ember-banner/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/qiancheng19494/ember-banner/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

A turn-based tactics game in a single offline HTML file. The old kingdom is
ash, but its banner still burns: lead four companions through **three
battles** — a river ford, a forest ambush, and the storming of the Ember
Keep — against an AI that hunts your fragile units, secures kills, heals its
own wounded, and fights from cover.

## How to play

Open `game/index.html` in any desktop browser. No network, no build step.

- **Your party:** ♞ Knight (armoured front line), ➶ Archer (shoots 2–3
  tiles, helpless up close), ✦ Mage (huge damage, fragile), ✚ Cleric
  (heals allies for 11 HP).
- Click a blue unit: **blue tiles** are where it can move, **red-ringed
  enemies** can be attacked, **green-ringed allies** can be healed. Hover a
  target to see the damage forecast — including the counterattack.
- Each unit moves and acts once per turn; then the enemy phase begins.
  Defenders **counterattack** if the attacker is inside their range, so
  poke archers point-blank and keep your mage out of reach.
- **Terrain matters:** forests (+2 DEF) and hills (+3 DEF) slow movement,
  forts (+2 DEF) also heal 4 HP per turn, rivers are impassable except at
  bridges. Damage has a small ±1 variance and a 10% critical chance (×1.5).
- Win a battle and the party grows (+2 max HP, +1 ATK), recovers half its
  wounds, and carries its fallen back to fight again at half strength.
  Finish the campaign for a grade from S to C.
- **Keyboard:** arrows move the cursor, `Enter` selects/confirms, `Tab`
  cycles ready units, `W` wait, `U` undo move, `E` end turn, `Esc` cancel,
  `M` mute. Sound effects are synthesized with WebAudio — no audio files.

## The enemy AI

Each foe evaluates every tile it can reach against every target in range,
scoring expected damage, kill security, terrain cover, exposure to your
party's next phase, and counterattack risk. Enemy clerics heal wounded
allies; units with nobody in reach advance on your nearest companion while
preferring defensive ground.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, canvas-rendered, ~10×8
  grid, zero dependencies, works offline from `file://`).
- `screenshots/` — renders of the game (movement range, mid-battle forecast,
  the final keep, campaign victory).
- `main.ts` — packages `game/` + `screenshots/` into `MAKEFUN_OUTPUT_DIR`
  (or `/output`) and writes `dossier.json` via `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — make.fun's dossier library, vendored as-is.

## Packaging

```sh
MAKEFUN_OUTPUT_DIR=/tmp/ember-out node main.ts
```
