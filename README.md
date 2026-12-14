# best-turn-based-tactics-game-20261213-1600-v4

[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/xenopatijaya/best-turn-based-tactics-game-20261213-1600-v4/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/xenopatijaya/best-turn-based-tactics-game-20261213-1600-v4/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

## ⚑ Bannerfall — 6-map campaign, banner aura, shrine tide, momentum chain links

A turn-based tactics game about a golden banner. Your hero carries it:
allies inside the blazing gold **Banner Aura** diamond get +2 ATK,
+1 DEF, and may move again after attacking. Glowing **Shrines** widen
the aura and pay **Valor** for hero abilities — Rain of Arrows, War
Horn, Banner Charge — and seizing one unleashes a **Tide Surge** that
heals every ally in the aura. The enemy hunts your shrines and your
hero, so every map is a fight over the light, not just a body count.

- **🔥 Momentum Chain (v3, drawn links v4)** — every attack, heal or shrine capture in
  a side's turn raises its chain; each later strike that turn deals
  +1 damage per chain step (max +3, shown in the forecast, never on
  counters). Sequencing a turn is a weapon — and the AI chains too.
- **Exact combat** — the forecast is the result. No hidden dice.
  Counterattacks, flanking (+25%), weapon triangle, cavalry charges,
  terrain defence, zone of control.
- **7 unit classes** — Banner Hero, Spearman, Archer, Cavalry, Mage,
  Healer, Skyrider — each with a clear counter and role.
- **6-map campaign** with varied objectives (rout, hold every shrine,
  survive 8 rounds, escort the hero, duel the Warlord boss), stars,
  and unlockable banner colours.
- **Skirmish** on 4 fields × 3 difficulties, plus a **daily map**.
- Competent AI that focus-fires, seizes shrines, builds momentum
  chains, uses terrain, retreats its healer, and won't suicide into
  a lethal counter.
- Big procedural sprites with faces, class badges and hero name tags,
  blazing aura diamond with rule tag, shrine beacons, gradient terrain
  with cliff shading, a visual systems rail (chain meter, Valor pips,
  ability cards, army HP chips), animated movement and strikes,
  outlined floating damage, WebAudio-synthesised sound, save/continue,
  mouse + touch + full keyboard control. One HTML file, zero
  dependencies.

## Play

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — it plays
offline with no network request.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored make.fun library
(`vendor/makefun-game.ts`).

## Screenshots

Staged with `?shot=cover|battle|forecast|victory&seed=7` (see
`shots.json`): title over a live shrine battle, movement ranges with a
live momentum chain, the exact forecast panel, and victory.
