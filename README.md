
# Tic Tac Toe Game

A simple, browser-based **Tic Tac Toe Game** built using HTML, CSS, and JavaScript. Two players take turns placing **O** and **X** on a 3 × 3 grid. The game checks the winning combinations and displays a message when a player wins.

## Features

- 3 × 3 interactive game board
- Two-player gameplay (O and X)
- Automatic turn switching after each move
- Winner detection using possible winning patterns
- Winning message displayed when a player wins
- Board is disabled after a winner is detected
- Reset Game and New Game buttons to start again
- Responsive sizing using viewport-based CSS units

## Technologies Used

- **HTML5** – Creates the game structure.
- **CSS3** – Styles the board, buttons, and layout.
- **JavaScript** – Handles player turns, click events, winner detection, and game reset.

## Project Structure

```text
game-main/
│
├── index.html
├── style.css
├── app.js
└── README.md
```

- `index.html` – Contains the structure of the game.
- `style.css` – Contains the styling and layout.
- `app.js` – Contains the game logic and functionality.
- `README.md` – Contains project documentation.

## How to Run

1. Download or clone this repository.
2. Open the project folder in your system.
3. Open the `index.html` file in any modern web browser.
4. Start playing by clicking on an empty square.

**Note:** No additional installation or dependencies are required.

## How to Play

1. Player **O** starts the game.
2. Player **X** takes the next turn.
3. Players take turns selecting empty squares on the board.
4. The first player to get three matching symbols in a horizontal, vertical, or diagonal line wins.
5. Select **New Game** or **Reset Game** to clear the board and play again.

## Winning Combinations

The game checks all eight possible winning combinations:

- Three horizontal rows
- Three vertical columns
- Two diagonal combinations

## Future Improvements

- Detect a draw when all squares are filled and there is no winner.
- Add a score tracker for both players.
- Add sound effects and animations.
- Improve the overall user interface.

## Author

Created as a beginner-friendly JavaScript project to practice HTML, CSS, and JavaScript concepts.
