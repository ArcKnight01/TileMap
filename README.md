<h1 align="center">TileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

SFML tile-map game that loads or builds a 20x20 map of tiles, places a character on it, and includes a tile pathfinding routine.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

**Repository:** [github.com/ArcKnight01/TileMap](https://github.com/ArcKnight01/TileMap)

## Installation

- Windows with [Visual Studio](https://visualstudio.microsoft.com/) and the "Desktop development with C++" workload
- [SFML](https://www.sfml-dev.org/download.php); the project expects headers at `C:/Program Files/SFML/include` and the matching `lib` folder

```bash
git clone https://github.com/ArcKnight01/TileMap.git
```

## Build

Open `TileMap.sln` in Visual Studio, select a configuration (Debug/Release, x86/x64), and build with **Build > Build Solution**.

## Usage

Run from Visual Studio with **Debug > Start Without Debugging** (Ctrl+F5).

## Dependencies

- [SFML](https://www.sfml-dev.org/)

## File Structure

```text
TileMap/
├── TileMap/
│   ├── Textures/
│   │   ├── checkPointTile.png
│   │   ├── emptyTile.png
│   │   ├── endTile.png
│   │   ├── floorTile.png
│   │   ├── startTile.png
│   │   └── wall.png
│   ├── a.txt
│   ├── character.cpp
│   ├── character.h
│   ├── default.txt
│   ├── dungeon.txt
│   ├── stdafx.cpp
│   ├── stdafx.h
│   ├── targetver.h
│   ├── Tile.cpp
│   ├── Tile.h
│   ├── TileMap.cpp
│   ├── TileMap.vcxproj
│   ├── TileMap.vcxproj.filters
│   └── Unamed_Map.txt
├── .gitattributes
├── .gitignore
├── README.md
└── TileMap.sln
```

## Key Files

- [`TileMap.sln`](TileMap.sln): Visual Studio solution.
- [`TileMap/Tile.cpp`](TileMap/Tile.cpp): Implementation of `Tile`.
- [`TileMap/Tile.h`](TileMap/Tile.h): Declarations for `Tile`.
- [`TileMap/TileMap.cpp`](TileMap/TileMap.cpp): Program source (`main`).
- [`TileMap/character.cpp`](TileMap/character.cpp): Implementation of `character`.
- [`TileMap/character.h`](TileMap/character.h): Declarations for `character`.
- [`TileMap/stdafx.h`](TileMap/stdafx.h): Precompiled-header support.

## References

- Source comments credit the [iD Tech](https://www.idtech.com/) "Game Plan" SFML template/curriculum as the starting point.

## Authors and Contributors

- [ArcKnight01](https://github.com/ArcKnight01): Repository owner.
