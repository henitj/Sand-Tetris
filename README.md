## README.md

# Sand-Tetris

**Sand-Tetris** is a "liquid" version of the classic arcade game. Instead of locking rigid blocks into place, every piece is composed of individual particles that obey cellular automata physics. When a piece lands, it crumbles, flowing into gaps and creating a dynamic, shifting pile.

URL - https://sand-tetris-iota.vercel.app/

## 🚀 Features
* **Particle Physics Engine:** Implements a "Falling Sand" cellular automata algorithm for every pixel on the grid.
* **Tetromino Logic:** Standard Tetris shapes and rotation mechanics, maintained until the moment of impact.
* **Dynamic Line Clearing:** Lines are cleared when a horizontal row is sufficiently saturated with sand, triggering a satisfying collapse of the particles above.
* **Efficient Rendering:** Uses a custom buffer system to handle thousands of active particles at 60 FPS.
* **Collision States:** Sophisticated handling of "Solid," "Falling," and "Active Piece" states for every coordinate.

## 🛠️ Technical Stack
* **JavaScript (ES6):** Core simulation logic and particle state management.
* **HTML5 Canvas:** Pixel-level manipulation using `ImageData` for high-performance rendering.
* **CSS3:** Retro-modern UI styling.

## 🕹️ How to Play
1. **Clone the repository:**
   ```bash
   git clone https://github.com/HenitJain/Sand-Tetris.git
   ```
2. **Launch:**
   * Open `index.html` in your browser.
3. **Gameplay:**
   * **Left/Right Arrows:** Move the falling piece.
   * **Up Arrow:** Rotate the piece.
   * **Down Arrow:** Soft drop.
   * **Goal:** Fill rows horizontally with sand to clear them and prevent the pile from reaching the top.

## 📂 Project Structure
* `index.html`: Canvas host.
* `sand.js`: The cellular automata engine (handles the "falling" behavior).
* `tetris.js`: Logic for piece spawning, rotation, and player input.
* `README.md`: Documentation.

## ⚙️ Logic: Cellular Automata (Falling Sand)
The core of the "sand" effect is a simple set of rules applied to every particle $(x, y)$ in the grid:
1. If the space below $(x, y+1)$ is empty, move the particle down.
2. If the space below is occupied, check the bottom-left $(x-1, y+1)$ and bottom-right $(x+1, y+1)$ spaces.
3. If either is empty, move the particle diagonally to simulate "piling" and "sliding."



This creates the characteristic pyramid-like piles seen in sand simulations rather than a flat, blocky stack.
