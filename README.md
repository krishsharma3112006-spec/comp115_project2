# Alien Invasion

A 2D arcade shooter written in Python and Pygame for COMP 115 Project 2, by Samreet Mann & Krish Sharma. Based on *Python Crash Course* (Chapters 12–14).

Pilot your ship at the bottom of the screen and shoot down waves of invading aliens. Every cleared wave spawns a new fleet that moves faster (1.1x speed) and awards more points (1.5x score). You start with 3 ships—if an alien hits your ship or reaches the bottom of the screen, you lose a life.

## How to run

1. Install Python from [python.org](https://www.python.org).
2. Install Pygame in your terminal:

   ```
   pip install pygame
   ```

3. Download `alein_invasion.py`.
4. Run the game from your terminal:

   ```
   python alein_invasion.py
   ```

5. Click **Play** or press **P** to start.

## Controls

- **P** or **Click Play**: Start the game
- **Left / Right Arrow (`←` / `→`)**: Move the ship
- **Spacebar**: Fire a bullet (up to 3 on screen at once)
- **Q**: Quit the game

## Classes

The game uses an object-oriented design built around 8 Python classes running at a locked 60 FPS in a 1000 × 700 window:

| Class | Responsibility | Key Method |
|-------|----------------|------------|
| `Settings` | Screen size, bullet/ship limits, and speed/score scaling | `increase_speed()` |
| `GameStats` | Tracks lives, score, level, and JSON high score | `save_high_score()` |
| `Ship` | Player movement with float positioning and screen clamping | `update()` |
| `Bullet` | Upward projectile motion and drawing | `draw_bullet()` |
| `Alien` | Fleet sprite movement and screen edge detection | `check_edges()` |
| `Button` | Clickable Play start overlay | `draw_button()` |
| `Scoreboard` | HUD for current score, high score, level, and remaining ships | `show_score()` |
| `AlienInvasion` | Main game controller and 60 FPS execution loop | `run_game()` |

## Custom features

- **Saved High Score**: Automatically loads and saves your all-time high score in `high_score.json` using `json` and `pathlib`.
- **Press P to Play**: Lets you start a new round immediately from the keyboard without clicking the Play button.
- **Safe Image Fallback**: Loads `images/ship.bmp` and `images/alien.bmp` if available, or automatically draws clean colored fallback sprites if the image files are missing.

## Key methods

- `run_game()`: runs the main 60 FPS game loop (read input, update state, check hits, flip frame)
- `_check_events()`: responds to key presses, key releases, mouse clicks, and window close events
- `_start_game()`: resets settings, stats, bullets, and the alien fleet to begin a new round
- `_fire_bullet()` and `_update_bullets()`: fires bullets, moves them upward, and deletes off-screen bullets
- `_check_bullet_alien_collisions()`: removes hit aliens and bullets, updates the score, and advances to the next level when a wave is cleared
- `_create_fleet()` and `_update_aliens()`: builds the alien grid, drops the fleet and reverses direction at screen edges, and checks for collisions
- `_ship_hit()`: deducts a ship life, resets the fleet, or ends the game when no ships remain
