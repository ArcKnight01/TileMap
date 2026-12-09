<h1 align="center">TileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/graphics-SFML-8CC445" alt="SFML" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
</p>

A tile-based map creator built in C++ with SFML (Visual Studio).

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

Originally created for my EZ-Shop startup as a way to map a grocery store for customer navigation, I revamped it into a general map creator: click tiles to build walls, mazes, or arenas, save and load configurations, and control a character within the map. Handy for RPG-style games. Created September 2022.

> **Continued in [AStarTileMap](https://github.com/ArcKnight01/AStarTileMap).** That repo is this code moved to CMake (it runs on Linux and in VS Code), with the A\* path planning this project was meant to have, the merged navigation graph, and clearer tile highlights. This repo is kept as the original Visual Studio version.

## Build

Open the solution in Visual Studio (project toolset `v142`) with SFML configured, then build and run the x64 configuration.

## Usage

Open `TileMap.sln` in Visual Studio and run. The program first asks **in the console** for a map name (`a`, `default`, `dungeon`, `Unamed_Map`, or Enter for `default`), then opens the window. Textures and maps are loaded from the `TileMap/` project folder.

**Controls:**

- **Left click**: Select a tile.
- **Space**: On the selected tile: ground ↔ wall (a start or end tile turns back into ground).
- **Right click**: Select a tile and toggle it at once.
- **Enter**: On the selected ground tile: place the start, then the end. On a start or end tile: remove it.
- **W A S D**: Move the character.
- **E**: Save the map to `<name>.txt` and close.
- **Esc**: Quit without saving.

## Dependencies

- [SFML](https://www.sfml-dev.org/): Graphics, windowing, and text rendering.

## File Structure

```text
TileMap/
├── TileMap/
│   ├── Textures/
│   ├── character.cpp
│   ├── character.h
│   ├── stdafx.cpp
│   ├── stdafx.h
│   ├── targetver.h
│   ├── Tile.cpp
│   ├── Tile.h
│   ├── TileMap.cpp
│   ├── TileMap.vcxproj
│   ├── TileMap.vcxproj.filters
│   ├── a.txt
│   ├── default.txt
│   ├── dungeon.txt
│   └── Unamed_Map.txt
├── TileMapOLD.sln
└── README.md
```

- [`TileMapOLD.sln`](TileMapOLD.sln): Visual Studio solution. (`TileMap.sln` is tracked in git but deleted from this working copy.)

## Key Files

- [`TileMap/TileMap.cpp`](TileMap/TileMap.cpp): `main()`: window, input, and game loop (based on the iD Tech Game Plan SFML template).
- [`TileMap/Tile.cpp`](TileMap/Tile.cpp) / [`TileMap/Tile.h`](TileMap/Tile.h): `class Board`: the 20×20 grid, drawing, editing, load/save, `pathfinding()` stub.
- [`TileMap/character.cpp`](TileMap/character.cpp) / [`TileMap/character.h`](TileMap/character.h): `class Character`: the player moved with WASD.
- `TileMap/stdafx.*` / `TileMap/targetver.h`: Visual Studio template leftovers.
- [`TileMap/Textures/`](TileMap/Textures/): Tile sprites (start, end, checkpoint, floor, wall, empty).
- `TileMap/*.txt`: Saved map data files (`default.txt`, `dungeon.txt`, `Unamed_Map.txt`, `a.txt`).

### How the code works

**`main()`**: opens a 1000×1000 window with a 20×20 `Board` (50 px tiles), asks for the map name (`importBoard`), and spawns the `Character` on the start tile. Every frame it reads input into flags on the board or the character, calls `convertTile()` to apply edits, then draws the board and the character.

**`Board` (Tile.h/.cpp)**

- `tileTypes`: one `tiletype` per tile (`wall`, `ground`, `startnode`, `endnode`, `checkpoint`). Tile `i` is at column `i % 20`, row `i / 20`.
- `getTileN(x, y)` converts pixels to a tile number; `getTilePos(i)` converts a tile number to pixels.
- `convertTile()` applies Space (wall/ground) and Enter (start/end) to the selected tile.
- `drawBoard()` draws each tile's sprite plus the selection and hover colours.
- `importBoard()` / `exportBoard()` load and save `<name>.txt`: 400 numbers, one per line (`0` ground, `1` wall, `2` start, `3` end).
- `pathfinding()` is an unfinished A\* stub: it only adds the start to the open list. AStarTileMap implements it.

**`Character`**: moves with velocity and friction, and `updateNavigation()` stops it at walls by checking the 8 tiles around it. It marks the tile it's standing on as a yellow `checkpoint`.

## References

- [GitHub repository](https://github.com/ArcKnight01/TileMap)
- [AStarTileMap](https://github.com/ArcKnight01/AStarTileMap): Continuation of this project.

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01): Author.

## Notes

- Same origin as `ArcKnight01/TileMap` in this workspace.
