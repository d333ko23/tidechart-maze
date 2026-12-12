# Tidechart — Sail the Canal Maze to the Lighthouse

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/d333ko23/tidechart-maze/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/d333ko23/tidechart-maze/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

Entry for the [make.fun "Make the best maze game" bounty](https://make.fun/bounty/best-maze-game-20261212-1200).

An original browser maze game: sail a little boat through the terracotta
rooftops and teal canals of a dawn harbour town and reach the lighthouse.

- **Procedural harbours** — every level is a fresh braided maze, bigger and
  trickier than the last (8 named harbours, then endless growth).
- **Tide gates** — gold sluices on the loop canals open and shut on a 7-second
  tide cycle with a countdown bar and a warning blink. A shut gate never traps
  you: there is always another way round.
- **Currents** — pale arrows carry your boat one extra cell.
- **Star charts** — 3 hidden charts per harbour, +250 each; collect all three
  and sail fast for a 3-star finish.
- **A chart that fills as you sail** — the minimap paints in the canals you
  have explored, with your boat, found charts and the lighthouse marked.
- **Timed, counted runs** — live timer, stroke counter, score, speed bonus,
  per-harbour best time saved locally, hint line (−100), pause, restart.
- **Controls** — arrow keys / WASD, click any canal to sail there (pathfound),
  swipe, or the on-screen pad. Tiny WebAudio chimes, mutable with M.
- **Offline, no build step** — open `game/index.html` in a desktop browser, or
  run `node serve.ts` and visit http://localhost:8080. No network requests,
  no libraries, all art and sound drawn/generated in code.

MIT licensed.
