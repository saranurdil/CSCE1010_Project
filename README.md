# CSCE 1010 Project - Snake Game by Group 3

A classic Snake game built with Python and Tkinter. Pick your colors, speed, and board size from a start menu, then steer the snake around the board and eat food.

## Features

- **Start menu** with customizable settings before each game
- **Snake and food colors**: choose from preset colors or pick any color with the `+` chip
- **Adjustable speed**: slider from 1 (slow) to 10 (fast)
- **Four board square sizes**: Large, Medium, Small, and Tiny
- **Live score** shown above the board
- **Game over screen** with "Try again" and "Main Menu" buttons

## Requirements

- Python 3.6 or newer
- Tkinter (included with most Python installs)

No extra packages are needed. To check that Tkinter is available:

```bash
python -m tkinter
```

A small test window should appear. On some Linux systems you may need to install it first, for example `sudo apt install python3-tk`.

## How to run

1. Download or clone this project.
2. Open a terminal in the project folder.
3. Run the game:

```bash
python main.py
```

## How to play

1. On the menu, choose your snake color, food color, speed, and board square size.
2. Click **START**.
3. Use the arrow keys to steer the snake.
4. Eat the food to grow longer and score a point.
5. The game ends if the snake hits a wall or runs into its own body.

### Controls

| Key | Action |
|-----|--------|
| Up arrow | Move up |
| Down arrow | Move down |
| Left arrow | Move left |
| Right arrow | Move right |

The snake cannot instantly reverse into itself. For example, pressing Left while moving Right is ignored.

## Menu options

| Option | Choices | Notes |
|--------|---------|-------|
| Snake color | Green, blue, yellow, pink, white, or custom | The `+` chip opens a color picker |
| Food color | Red, orange, blue, magenta, cyan, or custom | The `+` chip opens a color picker |
| Speed | 1 to 10 (default 5) | Higher means a shorter delay between moves |
| Board squares | Large (70), Medium (50), Small (35), Tiny (25) | Size of each square in pixels |

The game board is always 600 x 600 pixels, so smaller squares mean a bigger grid and more room to play.

## How the game works

The game has four stages:

1. **Starting up**: the program creates the window, builds the menu and game screens, connects the arrow keys, and shows the menu.
2. **Menu screen**: the player picks options. Clicking START applies them and switches to the game screen.
3. **Playing**: on every turn the snake moves one square, checks whether it ate food, grows its tail, and checks for a crash.
4. **Game over**: the game stops and shows two buttons. "Try again" starts a fresh round with the same settings, and "Main Menu" returns to the options.

### Main parts of the code

| Part | What it does |
|------|--------------|
| `Snake` class | Stores the snake's body positions and draws its squares |
| `Food` class | Picks a random open square and draws the food |
| `next_turn()` | Runs once per tick: moves the snake, handles eating, checks collisions |
| `change_direction()` | Updates direction from key presses, blocking direct reversals |
| `check_collisions()` | Detects wall hits and self hits |
| `game_over()` | Shows the game over text and buttons |
| `ChoiceRow` class | Builds the clickable color and size chips on the menu |
| `start_game()` / `show_menu()` / `restart_game()` | Switch between screens and reset the game |

## Customizing

Most defaults are near the top of the file:

- `GAME_WIDTH` and `GAME_HEIGHT`: board size in pixels
- `BODY_PARTS`: starting snake length
- `SNAKE_COLORS`, `FOOD_COLORS`: preset color choices on the menu
- `CELL_SIZES`: the square size options
- The speed formula in `start_game()`: `SPEED = 200 - speed * 17` (milliseconds between moves)

## Known limitations

- **Uneven board edges**: Large (70) and Small (35) squares do not divide evenly into 600 pixels, so there is a thin partial strip on the right and bottom edges. The snake can enter it, but food never appears there. Medium (50) and Tiny (25) fit the board exactly.
- **No high score saving**: the score resets when the game restarts.
- **No pause button**.

## Ideas for future improvements

- Save and show a high score
- Add a pause key
- Add sound effects
- Making a more complex style

## Authors

- Sara Nurdil
- Trey Fitzhugh
- Xicheng Zhao
