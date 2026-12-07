# Miso and the Missing Moonfish

[![make.fun bounty](https://make.fun/badge/best-point-and-click-game-20261206-2000.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![rank](https://make.fun/badge/best-point-and-click-game-20261206-2000/deliverer-wy/click-game-makefun/rank.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)
[![reward](https://make.fun/badge/best-point-and-click-game-20261206-2000/deliverer-wy/click-game-makefun/reward.svg)](https://make.fun/bounty/best-point-and-click-game-20261206-2000)

A point-and-click adventure in a single HTML file: a cat detective, a stolen
glowing fish, and one dark lighthouse on Lantern Festival night.

## The case

The Lantern Festival is tonight and the harbour's lighthouse has gone dark:
someone has taken the Moonfish, the glowing fish whose light steers the
lantern boats home. You play Miso, the harbour's smallest detective. Work the
pier, question Captain Beak the pelican, bargain with Biscuit — a very round
dog with a key on his collar — and get into the lighthouse before moonrise.

## How to play

- Click a hotspot to look at it, talk to it, or pick it up.
- Click an item in the inventory strip to select it, then click where it
  should be used; some puzzles chain two or three steps.
- The 💡 Hint button (top right) always names the exact next step, so the
  case can be finished in one sitting of about 5–10 minutes, with no dead
  ends and nothing to save.

## Repository layout

- `main.ts` — the hand-in program (Node 22, standard library only): copies
  `game/` and `screenshots/` to the output directory and writes
  `dossier.json` with the vendored library.
- `game/index.html` — the whole game: four hand-drawn SVG scenes (the pier,
  the market alley, the lighthouse and its interior), inventory, dialogue
  and puzzles, all inline — no build step, no dependencies, no network.
- `screenshots/` — three screenshots of the game in play; the first by name
  is the cover.
- `vendor/makefun-game.ts` — the kit's dossier library, copied unchanged.

## License

MIT — see `LICENSE`.
