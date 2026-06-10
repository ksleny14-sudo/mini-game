# PixelSurvivor (Vue 3 Survival Prototype)

**Name:** kanobana singiza leny  
**Student ID:** (fill in your real student ID)

## Live URL
(Will be updated after Netlify deploy)

## GitHub Repo
(Will be updated after pushing to GitHub)

---

## Interaction model (why it’s good for a non-technical audience)
This prototype is a simple **keyboard dodge** game: use **← and →** to move the character left/right, while hazards spawn and fall from the top.
The rules are easy to understand (stay alive, avoid touching hazards) and the input is familiar because it uses the standard arrow keys, so camp participants can start playing immediately without learning complex controls.

---

## How to play
- Survive as long as possible.
- Every second survived increases your score.
- As your score grows, hazards spawn faster and move faster.
- When health reaches 0, the game ends and shows your final score.
- Click **Restart** to play again.

---

## Design notes (game architecture)
- **App.vue** owns global game state: `score`, `health`, `isGameOver`, `activeHazards`.
- **GameBoard.vue** renders the playfield on a **Canvas** and moves the player with keyboard input.
- **GameHUD.vue** displays score, health bar, and survival time.
- **GameOver.vue** shows an overlay and emits `restart`.

Collision is checked in `App.vue` every frame via `@playerStep` emitted from the board.
Difficulty scales by adjusting hazard spawn interval and hazard fall speed based on score.

---

## One challenge encountered
**Challenge:** keeping hazard collision + rendering in sync.

**Solution:** rendering is done every animation frame in `GameBoard.vue`, while collision + hazard removal is centralized in `App.vue`. The board emits the player position each frame (`playerStep`), and `App.vue` applies collision logic against the canonical `activeHazards` array.

