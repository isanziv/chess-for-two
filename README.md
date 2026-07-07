# Chess for Two ♟

A complete two-player chess game in a **single HTML file** — no dependencies, no build step. Open `index.html` in any browser and play.

## Features

- Full rules engine: legal move validation, check, checkmate, stalemate
- Special moves: castling (both sides), en passant, pawn promotion with piece picker
- Draw detection: insufficient material and the fifty-move rule
- Move highlighting: tap a piece to see legal moves (dots) and captures (rings)
- Tournament-style scoresheet with standard algebraic notation (e.g. `Nf3`, `O-O`, `exf6`, `bxa8=Q+`)
- Chess-clock-style turn panels with captured pieces and material advantage
- Responsive layout for desktop and mobile, keyboard-accessible squares

## Play online

Enable GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root) and the game will be live at:

```
https://isanziv.github.io/chess-for-two/
```

Or simply download `index.html` and open it locally.

## How to play

1. White moves first — click a piece to see its legal moves, then click a destination square
2. Players alternate turns on the same device
3. When a pawn reaches the last rank, choose your promotion piece
4. The game announces check, checkmate, stalemate, and draws automatically
5. Hit **New game** to reset the board

---

Built with Claude.
