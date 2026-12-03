# Chess Game Review

A free, unlimited chess.com-style game review that runs entirely in the browser.

- Loads recent games for a chess.com account via the public API (no login)
- Stockfish 19 (lite NNUE, WebAssembly) analyses every move locally
- Move labels (Brilliant → Blunder), coach notes, accuracy, practice-your-mistakes, explore lines, history
- **What to take from this game**: up to 3 lessons per review (mistake themes like hanging pieces or missed tactics, moving too fast, castling/early-queen habits) plus where you left opening theory
- **Daily training**: your past mistakes become puzzles, repeated with growing gaps (spaced repetition), 5 per session
- **Openings**: your results by opening from recent games, plus short Study/Drill courses (QGD, QGA, Slav, Pirc, King's Indian)

Third-party: Stockfish (GPLv3, via stockfish.js by Nathan Rugg), chess.js (BSD-2), opening names from lichess-org/chess-openings (CC0).

Live at https://kazp321.github.io/chess-review/
