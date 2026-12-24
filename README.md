<!-- yowanda-polish:start -->
<div align="center">

# 🎮 tiny-chess-01: a 4 KB Python chess engine

### Original 4 KB Python chess engine for make.fun tiny-chess-01

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=2800&pause=900&color=8957E5&center=true&vCenter=true&width=720&lines=Original+4+KB+Python+chess+engine+for+make.fun+tiny-chess-01;Game+%C2%B7+Python;Built+by+%40yowanda" alt="Project typing banner" />

<br/>

![Stack: Python](https://img.shields.io/badge/Stack-Python-8957e5?style=for-the-badge&logo=python&logoColor=white) ![Type: Game](https://img.shields.io/badge/Type-Game-24292f?style=for-the-badge) [![Stars](https://img.shields.io/github/stars/yowanda/tiny-chess-01?style=for-the-badge&color=8957e5)](https://github.com/yowanda/tiny-chess-01/stargazers) [![Last commit](https://img.shields.io/github/last-commit/yowanda/tiny-chess-01?style=for-the-badge&color=8957e5)](https://github.com/yowanda/tiny-chess-01/commits)

</div>

---

## ✨ At a glance

| | |
|---|---|
| **Project** | `tiny-chess-01` |
| **Category** | 🎮 Game |
| **Primary stack** | Python |
| **Visibility** | Public |

<details>
<summary><b>About this repository</b></summary>

Part of [@yowanda](https://github.com/yowanda)'s game portfolio. The original project documentation is preserved below.

</details>

> [!NOTE]
> Archived creative/agent experiment. The original entry and implementation are preserved below.

---

<!-- yowanda-polish:end -->
An original chess engine in a single `main.py` of 4,054 bytes. It plays
every game through the env at `MAKEFUN_ENV_URL` and picks its move by
search, never by clock: a fixed 50,000-node budget per move, so a live
trial and its replay play the same moves.

## How it plays

- 0x88 board, negamax alpha-beta with iterative deepening.
- Quiescence over captures and promotions; transposition table with
  killer moves and history ordering; null-move pruning and futility
  pruning. No PVS and no LMR: both were tried and measured worse in
  local gauntlets, so they were removed. PVS plus LMR scored 3.0/16
  (Elo 933 area) and a plain-PVS variant 2.5/16, against 8.0/16 for
  this plain alpha-beta version — the reductions corrupted the search
  instead of speeding it up, so the engine keeps the simple search
  and spends its bytes on the evaluation instead.
- Evaluation: material plus PeSTO middlegame piece-square tables,
  bishop pair, pawn structure (passed, doubled, isolated pawns),
  tempo bonus, pawn shield, and a move-count safety net that never
  returns a move outside the env's legal list.

## Strength

Measured locally on the practice gauntlet (16 games, 8 house engines, no crash, no time forfeit):
8.0/16, 1,396 Elo (official MLE against the gauntlet anchors) — above
the sunfish 4 KB baseline of 1,360. Wins against nodes-100k, nodes-250k,
nodes-500k and nodes-1M in the test run.

## Run

The engine needs the trial env; it reads `MAKEFUN_ENV_URL` and loops
`POST /game` then `POST /move` until every game is done. It uses only
the Python standard library and reads no other file.

## License

MIT. See LICENSE.

---

<div align="center">

Built and maintained by [@yowanda](https://github.com/yowanda) · [Back to top](#readme)

<img src="https://capsule-render.vercel.app/api?type=waving&color=2f81f7&height=70&section=footer" alt="" />

</div>
