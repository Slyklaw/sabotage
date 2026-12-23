# Sabotage — Game Design Document

**Version:** 1.1 (open questions resolved; ready for implementation)
**Genre:** Two-player, turn-based abstract strategy board game
**Platform:** Web app (HTML, CSS, JavaScript — no external dependencies)

---

## 1. Overview

Sabotage is a two-player, turn-based strategy game played on a 15×7 board. Each player commands four pieces and competes to seize the **Crown**, a special piece placed at the center of the board, and carry it back to their Home square. Alternatively, a player can win by eliminating every opponent piece. The game is designed for quick learning — movement is simple, positions are visible at a glance — and for tense endgames, since losing all pieces means losing the game.

## 2. Technical Requirements

- **Stack:** Plain HTML, CSS, and JavaScript. No frameworks, libraries, or build tools.
- **Theme:** Modern dark color scheme.
- **Visual style:** Should evoke classic board games such as chess or checkers.
- **Layout:**
  - The board scales to fit the window while keeping every space square.
  - The whole game (board plus UI) is centered and fully visible without scrolling.
  - Square spaces alternate between two colors in a checkerboard pattern. This is purely cosmetic and has no effect on gameplay.
- **Input:** Simple click/tap interface — click a piece to select it, then click a highlighted destination to move it.

## 3. Board and Coordinates

- The board is a grid of **15 columns × 7 rows** of square spaces.
- Positions are identified by a tuple **(column, row)** using **0-based indexing**.
  - Example: the top-left space is (0, 0); the top-right is (14, 0).
- **Board center:** (7, 3) — where the Crown is placed at the start.
- **Player 1 Home:** (3, 3) — the center of the left side.
- **Player 2 Home:** (11, 3) — the center of the right side.
- Each Home square is colored with the color of its corresponding player.

## 4. Players, Scores, and HUD

| Player | Color | Score | Start |
|--------|-------|-------|-------|
| Player 1 | (player color with good contrast against the board) | Upper-left corner | Pieces begin adjacent to Home at (3, 3) |
| Player 2 | (different player color with good contrast against the board) | Upper-right corner | Pieces begin adjacent to Home at (11, 3) |

- **Score:** A player's score equals the number of that player's pieces currently on the board.
- **HUD:**
  - Upper-left: "Player 1" label and their score.
  - Upper-right: "Player 2" label and their score.
  - Top center: an indicator of whose turn it is.
- Players sit on opposite sides of the board, mirroring each other.

## 5. Pieces and Setup

At game start:

- Each player has **4 pieces**, placed on the squares orthogonally adjacent to their Home:
  - Player 1: (2, 3) West, (3, 2) North, (3, 4) South, (4, 3) East.
  - Player 2: (10, 3) West, (11, 2) North, (11, 4) South, (12, 3) East.
- **The Crown** is placed at the board center, (7, 3).
- The Crown is a distinct piece type, not a Player piece.

## 6. Turn Structure

1. On a player's turn, they click one of their own pieces to select it.
2. The game highlights all legal destination squares for that piece.
3. The player clicks a highlighted square to move the piece.
4. Movement resolves (see Section 8), then the turn passes to the opponent.

**Stalemate/pass rule:** If a player cannot move (every piece has no legal destinations) but still has pieces on the board, the game does **not** end in a stalemate — the turn simply passes to the opponent. Play continues until a win condition is met. (If a player has no pieces at all, that player has already lost under Win Condition 2.)

## 7. Movement Rules

Pieces move like a chess **Queen**, but with a twist: the distance of the move is dictated by the board state at the moment of selection.

- **Cardinal directions only:** moves are limited to the eight queen directions — the four cardinal directions (N, S, E, W) and the four diagonals (NE, NW, SE, SW).
- **Distance N:** N is determined when the piece is selected — specifically, **N equals the number of pieces in the column containing that piece at the time of selection**. The Crown is *not* counted when determining N.
  - Example: if the selected piece sits in a column that contains exactly 3 pieces total (of either player, counting only player pieces), the legal destinations are the squares N, S, E, and W that many squares away, plus the four diagonal squares N±3/N±3 in each diagonal direction.
  - In offset notation, the valid destinations for distance N are (±N, 0), (0, ±N), (±N, ±N).
- **Blocking:**
  - A piece may **not** move off the board.
  - A piece may **not** land on a square occupied by a piece of the same player (including their own Crown, once captured).
  - A piece **may** land on a square occupied by an opponent's piece (see Capture, Section 8).

## 8. Captures and Crown Possession

- **Landing on an opponent's piece:** the opponent's piece is removed from the board and the owner's score decreases by 1.
- **Landing on the Crown:** the moving piece **takes the Crown**. That piece now carries the Crown for the rest of the game.
  - While a piece carries the Crown, display a visible indicator on it (e.g., a crown icon overlay or a distinct marker).
- The Crown can change hands if an opponent later lands on the piece carrying it (capturing it), at which point possession transfers to the capturing piece.

## 9. Win Conditions

The game ends immediately when either condition is met:

1. **Crown victory:** A player carries the Crown back to their own Home square.
   - A player who captured the Crown may return it Home on a later turn; they simply need to land the Crown-carrying piece on their Home square.
2. **Elimination victory:** A player removes all of the opponent's pieces from the board.

*(Design note for implementation: if the Crown lands on a Home square other than its owner's — e.g., Player 1 captures the Crown and moves it onto Player 2's Home — this does not trigger a win. Only landing on one's **own** Home counts.)*

## 10. Game End and Restart

- When the game is won, display a prominent **"Winner" banner** announcing the winner, with pride and panache.
- Show a **Restart** button alongside the banner.
- Clicking Restart:
  - Clears the banner.
  - Resets the board to the initial setup (pieces at their Home-adjacent squares, Crown at (7, 3)).
  - Resets both scores to 4 and returns the turn to Player 1.

## 11. Open Questions / Future Work

- **Draw or stalemate handling:** If a player cannot move but still has pieces, should the game continue, or be declared a stalemate? Current draft: pass the turn.
- **Crown on Home:** Should a Crown-carrying piece be allowed to sit on its own Home without triggering a win until the next condition? (Current draft: landing there wins immediately.)
- **Polish ideas:** move animation, sound effects, a move log, and an optional "undo last move" feature.

---

*This document supersedes the rough draft and serves as the reference specification for implementation.*
