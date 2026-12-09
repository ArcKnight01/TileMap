<h1 align="center">TileMap</h1>

<p align="center">
  <a href="https://isocpp.org/"><img src="https://img.shields.io/badge/language-C%2B%2B-00599C" alt="C++" /></a>
  <a href="https://www.sfml-dev.org/"><img src="https://img.shields.io/badge/graphics-SFML-8CC445" alt="SFML" /></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91" alt="Visual Studio" /></a>
</p>

A tile-based map creator written in C++ with SFML.

**Key Dependencies:** [SFML](https://www.sfml-dev.org/)

## Build

Open the solution in Visual Studio (project toolset `v142`) with SFML configured, then build and run the x64 configuration.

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

- [`TileMap/TileMap.cpp`](TileMap/TileMap.cpp): Program entry point and SFML window/main loop (based on the iD Tech Game Plan SFML template).
- [`TileMap/Tile.cpp`](TileMap/Tile.cpp) / [`TileMap/Tile.h`](TileMap/Tile.h): Tile class.
- [`TileMap/character.cpp`](TileMap/character.cpp) / [`TileMap/character.h`](TileMap/character.h): Character class.
- [`TileMap/Textures/`](TileMap/Textures/): Tile textures (start, end, checkpoint, floor, wall, empty).
- `TileMap/*.txt`: Saved map data files (`default.txt`, `dungeon.txt`, `Unamed_Map.txt`, `a.txt`).

## References

- [GitHub repository](https://github.com/ArcKnight01/TileMap)

## Authors and Contributors

- [Aidan Carrier](https://github.com/ArcKnight01): Author.

## Notes

- Same origin as `ArcKnight01/TileMap` in this workspace.
