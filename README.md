<h1 align="center">tileMap - 3.21.2023</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

**Repository:** [github.com/ArcKnight01/tileMap](https://github.com/ArcKnight01/tileMap)

## Table of Contents

- [Running it](#running-it)
- [Controls](#controls)
- [How the code works](#how-the-code-works)
- [Installation](#installation)
- [Build](#build)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [References](#references)
- [Authors and Contributors](#authors-and-contributors)

A map creator built in C++ with SFML (Visual Studio).

Originally created for my EZ-Shop startup as a way to map a grocery store for customer navigation, I revamped it into a general map creator -- click tiles to build walls, mazes, or arenas, save and load configurations, and control a character within the map. Handy for RPG-style games.

Created September 2022.

> **Continued in [AStarTileMap](https://github.com/ArcKnight01/AStarTileMap).** That repo is this code moved to CMake (it runs on
> Linux and in VS Code), with the A\* path planning this project was meant to have, the merged navigation graph, and clearer
> tile highlights. This repo is kept as the original Visual Studio version.

---

## Running it
Open `TileMap.sln` in Visual Studio and run. The program first asks **in the console** for a map name (`a`, `default`,
`dungeon`, `Unamed_Map`, or Enter for `default`), then opens the window. Textures and maps are loaded from the `TileMap/`
project folder.

## Controls
| Input | Effect |
|---|---|
| **Left click** | Select a tile |
| **Space** | On the selected tile: ground ↔ wall (a start or end tile turns back into ground) |
| **Right click** | Select a tile and toggle it at once |
| **Enter** | On the selected ground tile: place the start, then the end. On a start or end tile: remove it. |
| **W A S D** | Move the character |
| **E** | Save the map to `<name>.txt` and close |
| **Esc** | Quit without saving |

---

## How the code works

```
TileMap/
  TileMap.cpp        main(): window, input, game loop
  Tile.h/.cpp        class Board: the 20×20 grid, drawing, editing, load/save, pathfinding() stub
  character.h/.cpp   class Character: the player moved with WASD
  stdafx/targetver   Visual Studio template leftovers
  Textures/          tile sprites; *.txt saved maps
```

**`main()`**: opens a 1000×1000 window with a 20×20 `Board` (50 px tiles), asks for the map name (`importBoard`), and spawns
the `Character` on the start tile. Every frame it reads input into flags on the board or the character, calls
`convertTile()` to apply edits, then draws the board and the character.

**`Board` (Tile.h/.cpp)**
- `tileTypes`: one `tiletype` per tile (`wall`, `ground`, `startnode`, `endnode`, `checkpoint`). Tile `i` is at column `i % 20`, row `i / 20`.
- `getTileN(x, y)` converts pixels to a tile number; `getTilePos(i)` converts a tile number to pixels.
- `convertTile()` applies Space (wall/ground) and Enter (start/end) to the selected tile.
- `drawBoard()` draws each tile's sprite plus the selection and hover colours.
- `importBoard()` / `exportBoard()` load and save `<name>.txt`: 400 numbers, one per line (`0` ground, `1` wall, `2` start, `3` end).
- `pathfinding()` is an unfinished A\* stub: it only adds the start to the open list. AStarTileMap implements it.

**`Character`**: moves with velocity and friction, and `updateNavigation()` stops it at walls by checking the 8 tiles around it.
It marks the tile it's standing on as a yellow `checkpoint`.

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/tileMap
```

## Build

Open `TileMap/TileMap.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
tileMap - 3.21.2023/
├── TileMap/
│   ├── TileMap/
│   │   ├── Textures/
│   │   ├── a.txt
│   │   ├── character.cpp
│   │   ├── character.h
│   │   ├── default.txt
│   │   ├── dungeon.txt
│   │   ├── item.cpp
│   │   ├── item.h
│   │   ├── stdafx.cpp
│   │   ├── stdafx.h
│   │   ├── targetver.h
│   │   ├── Tile.cpp
│   │   ├── Tile.h
│   │   ├── TileMap.cpp
│   │   ├── TileMap.h
│   │   ├── TileMap.vcxproj
│   │   ├── TileMap.vcxproj.filters
│   │   ├── TileMap.vcxproj.user
│   │   └── Unamed_Map.txt
│   └── TileMap.sln
└── README.md
```

## Key Files

- [`TileMap/TileMap.sln`](TileMap/TileMap.sln): Visual Studio solution.
- [`TileMap/TileMap/Tile.cpp`](TileMap/TileMap/Tile.cpp): Implementation of `Tile`.
- [`TileMap/TileMap/Tile.h`](TileMap/TileMap/Tile.h): Declarations for `Tile`.
- [`TileMap/TileMap/TileMap.cpp`](TileMap/TileMap/TileMap.cpp): Implementation of `TileMap`.
- [`TileMap/TileMap/TileMap.h`](TileMap/TileMap/TileMap.h): Declarations for `TileMap`.
- [`TileMap/TileMap/character.cpp`](TileMap/TileMap/character.cpp): Implementation of `character`.
- [`TileMap/TileMap/character.h`](TileMap/TileMap/character.h): Declarations for `character`.
- [`TileMap/TileMap/item.cpp`](TileMap/TileMap/item.cpp): Implementation of `item`.
- [`TileMap/TileMap/item.h`](TileMap/TileMap/item.h): Declarations for `item`.
- [`TileMap/TileMap/stdafx.h`](TileMap/TileMap/stdafx.h): Precompiled-header support.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- The README from before the coding-standards reformat is kept as [`README_OLD.md`](README_OLD.md).
