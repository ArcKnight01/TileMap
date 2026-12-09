<h1 align="center">TileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

Older, non-updated version of the sFML tile-map game that loads or builds a 20x20 map of tiles, places a character on it, and includes a tile pathfinding routine.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

## Overview


A map creator built in C++ with SFML (Visual Studio).

Originally created for my EZ-Shop startup as a way to map a grocery store for customer navigation, I revamped it into a general map creator -- click tiles to build walls, mazes, or arenas, save and load configurations, and control a character within the map. Handy for RPG-style games.

Created September 2022.

> **Continued in [AStarTileMap](https://github.com/ArcKnight01/AStarTileMap).** That repo is this code moved to CMake (it runs on
> Linux and in VS Code), with the A\* path planning this project was meant to have, the merged navigation graph, and clearer
> tile highlights. This repo is kept as the original Visual Studio version.

---

### Running it
Open `TileMap.sln` in Visual Studio and run. The program first asks **in the console** for a map name (`a`, `default`,
`dungeon`, `Unamed_Map`, or Enter for `default`), then opens the window. Textures and maps are loaded from the `TileMap/`
project folder.

### Controls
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

### How the code works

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


**Repository:** [github.com/ArcKnight01/TileMap](https://github.com/ArcKnight01/TileMap)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/TileMap
```

## Build

Open `TileMap.sln`, `TileMapOLDVersionNonUpdated (2).sln`, `TileMapOLDVersionNonUpdated.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
TileMap/
├── TileMap/
│   ├── Textures/
│   │   ├── checkPointTile (2).png
│   │   ├── checkPointTile.png
│   │   ├── emptyTile (2).png
│   │   ├── emptyTile.png
│   │   ├── endTile (2).png
│   │   ├── endTile.png
│   │   ├── floorTile (2).png
│   │   ├── floorTile.png
│   │   ├── startTile (2).png
│   │   ├── startTile.png
│   │   ├── wall (2).png
│   │   └── wall.png
│   ├── a (2).txt
│   ├── a.txt
│   ├── character (2).cpp
│   ├── character (2).h
│   ├── character.cpp
│   ├── character.h
│   ├── default (2).txt
│   ├── default.txt
│   ├── dungeon (2).txt
│   ├── dungeon.txt
│   ├── stdafx (2).cpp
│   ├── stdafx (2).h
│   ├── stdafx.cpp
│   ├── stdafx.h
│   ├── targetver (2).h
│   ├── targetver.h
│   ├── Tile (2).cpp
│   ├── Tile (2).h
│   ├── Tile.cpp
│   ├── Tile.h
│   ├── TileMap (2).cpp
│   ├── TileMap (2).vcxproj
│   ├── TileMap.cpp
│   ├── TileMap.vcxproj
│   ├── TileMap.vcxproj (2).filters
│   ├── TileMap.vcxproj.filters
│   ├── Unamed_Map (2).txt
│   └── Unamed_Map.txt
├── (2).gitattributes
├── (2).gitignore
├── .gitattributes
├── .gitignore
├── README (2).md
├── README.md
├── TileMap.sln
├── TileMapOLDVersionNonUpdated (2).sln
└── TileMapOLDVersionNonUpdated.sln
```

## Key Files

- [`TileMap.sln`](TileMap.sln): Visual Studio solution.
- [`TileMap/Tile (2).cpp`](TileMap/Tile%20%282%29.cpp): Implementation of `Tile (2)`.
- [`TileMap/Tile (2).h`](TileMap/Tile%20%282%29.h): Declarations for `Tile (2)`.
- [`TileMap/Tile.cpp`](TileMap/Tile.cpp): Implementation of `Tile`.
- [`TileMap/Tile.h`](TileMap/Tile.h): Declarations for `Tile`.
- [`TileMap/TileMap (2).cpp`](TileMap/TileMap%20%282%29.cpp): Program source (`main`).
- [`TileMap/TileMap.cpp`](TileMap/TileMap.cpp): Program source (`main`).
- [`TileMap/character (2).cpp`](TileMap/character%20%282%29.cpp): Implementation of `character (2)`.
- [`TileMap/character (2).h`](TileMap/character%20%282%29.h): Declarations for `character (2)`.
- [`TileMap/character.cpp`](TileMap/character.cpp): Implementation of `character`.
- [`TileMap/character.h`](TileMap/character.h): Declarations for `character`.
- [`TileMap/stdafx (2).cpp`](TileMap/stdafx%20%282%29.cpp): Implementation of `stdafx (2)`.
- [`TileMap/stdafx (2).h`](TileMap/stdafx%20%282%29.h): Declarations for `stdafx (2)`.
- [`TileMap/stdafx.h`](TileMap/stdafx.h): Precompiled-header support.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.

## Notes

- Contains duplicate files with a ` (2)` suffix (for example `Tile (2).cpp`, `README (2).md`).
- `TileMap.sln` is deleted from the working tree (unstaged); `TileMapOLDVersionNonUpdated.sln` is present.
- Most files in this copy exist twice, as `name` and `name (2)` (for example `character.cpp` / `character (2).cpp`, `TileMapOLDVersionNonUpdated.sln` / `TileMapOLDVersionNonUpdated (2).sln`, `README.md` / `README (2).md`); the `(2)` files are kept as backups.
- Project toolset is `v142`; `TileMap.sln` is tracked in git but deleted from this working copy (`TileMapOLDVersionNonUpdated.sln` is the solution present).
- `README.md` and `README (2).md` originally both contained only the title "TileMap".
- An identical copy formerly at `ArcKnight01/ContainerForOldGitHubArcKnight01/` was merged into this one; the main TileMap repo lives at `C++ Repositories/TileMap`.
