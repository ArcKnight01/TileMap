<h1 align="center">TileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
  <a href="https://www.microsoft.com/windows"><img src="https://img.shields.io/badge/platform-Windows-0078D6" alt="Windows" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/library-SFML-8CC445" alt="SFML" /></a>
</p>

Older, non-updated version of the sFML tile-map game that loads or builds a 20x20 map of tiles, places a character on it, and includes a tile pathfinding routine.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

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
