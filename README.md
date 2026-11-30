# King Walk Chess

Chess where one side can only move its king and pawns. Its other pieces are frozen, but they still block and guard. **Mac only for the screen-reading tools, and those have never touched a real chess site.**

## Huh?

I wanted to play a friend who is allowed to move only some of their pieces, and to know what the best move for them actually is. So this is an engine for the restricted side. You play normally against it in a browser tab or the terminal, or you feed it a position and it tells you the best restricted move. It's for me and a friend, mostly, and for anyone who likes odd chess variants.

## The fun parts

- **Pick the rule.** King+pawns is the default, but `--rule` also does king only, knights, bishops, no-queen, never-retreat, captures-or-checks, and none. A new rule is one line in `RULES` in `kingwalk.py`.
- **Odds for the human.** Remove your own queen, rooks and so on to even the game out. I measured it against Stockfish capped at about 1320 Elo (rating on its own scale, not chess.com's): king-only with queen+rook odds scored 0.11, king+pawns with the same odds scored 0.74.
- **No deadlock.** If a rule leaves the engine with no legal move (a boxed-in king, say), it may only play a move that frees one for next turn. If nothing does, any move is allowed.
- **A real board in the browser.** `play.py` serves click or drag moves, start-position presets or any FEN, who moves first, an eval bar, captures, undo, flip and resign.
- **Game logs.** Every browser game is saved as a PGN with the settings, the result and the engine's eval and depth on each of its moves.
- **Live screen assistant.** It watches a board on your screen (Apple Vision for the board and OCR for the move list and clocks) and shows the suggested move in an overlay. Meant for games your friend knows about. Live chess.com and Lichess games forbid engine help.
- **Match and tune harness.** `match.py` plays it against Stockfish. `tune.py` random-searches the eval weights, and so far nothing beat the defaults beyond noise.
- **A Stockfish patch.** It adds a `KingWalkColor` UCI option to official Stockfish, so Stockfish can play the restricted side too.

## How?

Python with python-chess. Iterative deepening alpha-beta with a transposition table, check extensions, quiescence search and killer/history move ordering, over a move list filtered by the rule. `play.py` is a small local web server and `play.html` is the board.

## Run it

You need Python 3 (I use 3.15).

1. Set up:
   ```bash
   python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
   ```
2. Play in the browser, then open http://localhost:8766:
   ```bash
   .venv/bin/python play.py
   ```
3. Or play in the terminal:
   ```bash
   .venv/bin/python kingwalk.py --color white --time 3 [--odds q,r] [--rule NAME]
   ```
4. Best move for a position:
   ```bash
   .venv/bin/python kingwalk.py --suggest "FEN" --time 5
   ```
5. Any UCI GUI or lichess-bot can use `kingwalk_uci.py` (it has a `Rule` option).
6. Screen assistant (overlay at http://localhost:8765): show the start position, then run `.venv/bin/python screenread.py calibrate`. Optionally run `calibrate-text` the same way for the move list and clocks. Then start the watcher:
   ```bash
   .venv/bin/python watch.py --rule king+pawns --time 3
   ```
7. Matches against Stockfish need `brew install stockfish`. Use `--kw-depth` and `--sf-nodes` in `match.py` if you want results that don't move with machine load.
8. Tests: `.venv/bin/python -m pytest -q`. The suite has 40 tests and takes under a minute. One test starts the watcher overlay on port 8765, so it fails if something already holds that port.

To build the patched Stockfish, clone Stockfish into `vendor/Stockfish` (base commit `ff7cee4`), `git apply patches/stockfish-kingwalk.patch`, then `make -j build ARCH=apple-silicon`.

## Jank

- The screen reader and OCR are only tested on boards I drew myself. Real chess.com and Lichess sprites are untested.
- `watch.py` defaults to `--rule king`, while everything else defaults to king+pawns. Pass the rule yourself.
- The patched Stockfish still uses the old "any move when stuck" fallback, and it's only wired into `match.py`.
- Rules that depend on history ("alternate pieces") don't work, because the transposition table keys on position only.
- Not built: a plan layer, opponent-error modeling, a learned eval, an opening book, and a fair-handicap table per rating.
- The match numbers are noisy (about plus or minus 0.07) and the details live in `STATUS.md`.

`STATUS.md` has the per-feature verification state and the measured results.

## License

GPL-3.0, see `LICENSE`. It matches the Stockfish patch, which is GPL: share the source if you share a binary.
