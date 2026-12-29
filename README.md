# TimberMan Game (C++ & SFML)

A 2D arcade-style **TimberMan** game built in **C++** using the **Simple and Fast Multimedia Library (SFML)**. Chop the tree as fast as you can from the left or right side, dodge falling branches, and beat the countdown timer!

Developed as an academic game-development project.

---

## Game Description

The player controls a lumberjack standing on either side of a tall tree. Each press of the left or right arrow key chops a log away, increases the score, adds bonus time to the shrinking time bar, and shifts branches downward. If a branch reaches the player's side, the game ends with a gravestone (`rip.png`). If the time bar runs out, the game ends with a timeout message.

---

## Features

- **2D Rendering & Scene Composition:** Layered background, tree trunk, clouds, animated bee, player, axe, falling logs, branches, and gravestone sprites using `sf::Texture`, `sf::Sprite`, and `sf::View`.
- **Delta-Time Driven Movement:** Frame-rate-independent motion for three parallax clouds, a sine-wave flying bee, flying chopped logs, and the countdown timer using `sf::Clock` and `sf::Time`.
- **Dynamic Branch Spawning:** Six-slot branch stack that shifts down on every chop and randomly spawns left, right, or empty segments.
- **HUD Elements:** Real-time score counter, centered status messages (start, pause, timeout, game over), and a shrinking red countdown time bar.
- **Audio Feedback:** Chopping sound effect played via `sf::Sound` and `sf::SoundBuffer`.
- **Game States:** Start screen, pause/resume toggle, game-over collision detection, timeout handling, and instant restart.

---

## Technologies Used

- **Language:** C++ (C++17 compatible)
- **Multimedia Library:** SFML 2.5+ / 2.6+ (`graphics`, `window`, `audio`, `system`)
- **Build System:** CMake (3.16+) or direct `g++` compilation

> **Important:** This project uses the **SFML 2.x API** (`2.5` or `2.6`). It is not compatible with SFML 3.x without updating the API calls.

---

## Required Assets

The original media assets are **not bundled** in this repository. Before running the game, place the following files inside the `assets/` directory:

| Type  | Filename         | Description                  |
|-------|------------------|------------------------------|
| Image | `background.png` | Forest background image      |
| Image | `cloud.png`      | Moving cloud sprite          |
| Image | `bee.png`        | Flying bee sprite            |
| Image | `tree.png`       | Central tree trunk sprite    |
| Image | `branch.png`     | Tree branch sprite           |
| Image | `player.png`     | Lumberjack character sprite  |
| Image | `log.png`        | Chopped flying log sprite    |
| Image | `axe.png`        | Axe sprite                   |
| Image | `rip.png`        | Gravestone (game over) sprite|
| Font  | `KOMIKAP_.ttf`   | Game UI & HUD font           |
| Audio | `chop.wav`       | Tree chopping sound effect   |

If any required file is missing, the executable prints an error message naming the missing asset path and exits cleanly.

---

## Installation Requirements

### Linux (Ubuntu / Debian)
```bash
sudo apt update
sudo apt install g++ cmake libsfml-dev
```

### macOS (Homebrew)
```bash
brew install cmake sfml@2
```

### Windows (MSYS2 / MinGW-w64)
Install [MSYS2](https://www.msys2.org/), open the **MSYS2 MinGW 64-bit** terminal, and install the toolchain and SFML 2.x:
```bash
pacman -S mingw-w64-x86_64-gcc mingw-w64-x86_64-cmake mingw-w64-x86_64-sfml
```

---

## Compilation and Execution

> Always run the game from the **project root directory** (`TimberMan-Game/`) so that relative `assets/` paths resolve correctly.

### Option 1: Using `g++`
```bash
g++ src/TimberMan.cpp -o TimberMan -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio
./TimberMan
```
On Windows (PowerShell / MinGW):
```powershell
g++ src/TimberMan.cpp -o TimberMan.exe -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio
.\TimberMan.exe
```

### Option 2: Using CMake
```bash
cmake -S . -B build
cmake --build build
./build/TimberMan
```
On Windows:
```powershell
cmake -S . -B build
cmake --build build
.\build\TimberMan.exe
```
*(When configured with CMake, any files present in `assets/` are also copied next to the built executable.)*

---

## Game Controls

| Key           | Action                                   |
|---------------|------------------------------------------|
| `Enter`       | Start the game / Restart after game over |
| `Left Arrow`  | Chop from the left side                  |
| `Right Arrow` | Chop from the right side                 |
| `Space`       | Pause / Resume the game                  |
| Window Close  | Exit the game                            |

---

## Project Structure

```text
TimberMan-Game/
├── src/
│   └── TimberMan.cpp       # Main game source code
├── assets/
│   ├── .gitkeep            # Lists required images, font, and sound files
│   ├── background.png      # (add original asset)
│   ├── cloud.png           # (add original asset)
│   ├── bee.png             # (add original asset)
│   ├── tree.png            # (add original asset)
│   ├── branch.png          # (add original asset)
│   ├── player.png          # (add original asset)
│   ├── log.png             # (add original asset)
│   ├── axe.png             # (add original asset)
│   ├── rip.png             # (add original asset)
│   ├── KOMIKAP_.ttf        # (add original asset)
│   └── chop.wav            # (add original asset)
├── CMakeLists.txt          # CMake build configuration
├── .gitignore              # Git ignore rules for builds and IDE files
└── README.md               # Project documentation
```

---

## Screenshots

*No screenshots have been added yet. Once you place the original assets in `assets/` and run the game, you can capture gameplay screenshots and add them here (e.g., `docs/gameplay.png`).*

---

## Known Notes & Academic Scope

- The original game logic and coordinate layout are preserved from the submitted coursework implementation.
- Minor portability fixes were added so the code compiles cleanly with standard C++ compilers:
  - Added `#include <cstdlib>`, `#include <ctime>`, and `#include <iostream>`.
  - Changed `numBranches` to `const int` (replacing a non-standard C++ variable-length array).
  - Updated all asset paths to load from `assets/`.
  - Added `loadFromFile` error checking so missing assets report clearly instead of failing silently.
  - Seeded the random number generator with `srand(time(nullptr))`.
- The source code originally referenced `-lsfmlwindow` in a comment typo; the correct linker flag is `-lsfml-window`.
