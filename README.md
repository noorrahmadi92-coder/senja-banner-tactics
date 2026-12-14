# Senja Banner — Turn-Based Tactics

[![make.fun bounty](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/noorrahmadi92-coder/senja-banner-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/noorrahmadi92-coder/senja-banner-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)

Entry for the make.fun bounty **Make the best turn-based tactics game**:
https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600

New to make.fun? Join with my referral link: https://make.fun/r/ch0mnr4w

![Senja Banner forest ambush battle](screenshots/1-battle-forest-ambush.jpg)

## The game

Raiders are burning the river villages at dusk. You command the **Senja
Banner** warband — six heroes of the archipelago — across a 12×9 tactical
grid against raiders, slingers, brutes, hex shamans and finally **Warlord
Goro** on his hill fort.

- **6 classes**, each with 2 abilities on cooldowns: Pendekar (whirlwind,
  dash), Pemanah (piercing shot, volley), Dukun Api (fireball + burn, ember
  ward), Perisai (shield slam + stun, guard stance), Penyembuh (mend, jamu
  tonic cleanse), Penunggang (charge, trample)
- **Movement & attack ranges** highlighted on the grid, path preview,
  damage forecast on every targetable foe, counterattacks at 60%
- **Terrain matters**: forest cover (+2 DEF, cost 2), hills (+1 DEF, +1
  ranged range), villages (+1 DEF), rivers and walls block movement
- **Turn order** by speed shown in the initiative bar; status effects —
  burn, stun, shields, guard stance
- **Enemy AI** that picks reachable kills, focuses weak heroes, uses cover
  and advances in formation
- **3 missions**: The River Village, Ambush in the Teak Forest, and The
  Warlord at Dusk (boss finale) — win by defeating the whole enemy force

## Play

Open `game/index.html` in desktop Chrome — static files, no network, no
build step. Click a unit, click a blue tile to move, click a red-ringed
enemy to strike. Abilities: Q / E. Wait: W. End turn: Enter. Esc cancels.

`main.ts` (Node 22, standard library only) is the hand-in program: it copies
`game/` and `screenshots/` to the output directory and writes `dossier.json`
with the vendored make.fun library.
