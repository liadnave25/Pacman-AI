# Graphics — Pac‑Man AI (C++ / FreeGLUT)

Classic **Pac‑Man AI** implemented in **C++** with **(Free)GLUT** for rendering and input.

> This project focuses on grid search/pathfinding for Pac‑Man and ghosts, with real‑time OpenGL visualization.

---

## 🔎 Detected Overview
- **Tooling**: solutions — PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics.sln; vcxproj — PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Graphics.vcxproj
- **Rendering**: FreeGLUT, OpenGL, GLEW
- **Algorithms**: A*, BFS, DFS
- **Sources**: 8 C/C++ sources, 15 headers, 1 solution(s), 1 vcxproj(s), 0 image(s).

### Notable Files
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/main.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/AStar.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Cell.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/CompareNodes.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Edge.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Ghost.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Node.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Pacman.cpp`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/AStar.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Cell.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/CompareNodes.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Definitions.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Edge.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/freeglut.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/freeglut_ext.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/freeglut_std.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/Ghost.h`
- `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/glew.h`

---

## ✨ Features
- BFS pathfinding / search
- A* pathfinding
- DFS exploration
- Rendering and input via (Free)GLUT
- OpenGL drawing primitives
- GLEW initialization (extensions)

---

## 🧰 Build & Run

### Windows (Visual Studio)
1. Open the solution: `PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics.sln`.
2. Ensure **FreeGLUT** and **GLEW** are available (via vcpkg/NuGet or manual install).
3. Configure **Include** and **Library** paths:
   - Include path with `GL/glut.h` and `GL/glew.h`.
   - Library path with `freeglut.lib` and `glew32.lib`.
   - Linker → Input → Additional Dependencies: `opengl32.lib; glu32.lib; freeglut.lib; glew32.lib`.
   - Place `freeglut.dll` and `glew32.dll` next to the built `.exe` (or add to `PATH`).
4. Build **Debug x64** (match your libs) and **Start Debugging**.

### Linux (X11) / MSYS2-MinGW
- Install `freeglut` (and `glew` if used) + OpenGL dev headers.
- Example compile (single main file):
  ```bash
  g++ -std=c++17 main.cpp -lglut -lGL -lGLU -lGLEW -o pacman
  ./pacman
  ```

---

## 🕹️ Controls (typical)
- **Arrow keys / WASD** — Pac‑Man movement
- **Space / P** — Pause/Resume
- **R** — Reset board
- **1/2/3…** — Toggle debug overlays (BFS/A*/heatmap) if implemented  
> Check the GLUT keyboard callbacks in code for exact bindings.

---

## 🧪 Debugging Tips
- **No window**: ensure `freeglut.dll` is alongside the executable.
- **Linker errors**: verify `opengl32.lib`, `glu32.lib`, `freeglut.lib`; glew32.lib are linked.
- **Black screen**: confirm display callback clears/swaps buffers and your game loop updates state.
- **Index issues**: keep board indices in bounds; assert grid dimensions.

---

## 📦 Project Stats (detected)
- **C++ sources**: 8
- **Headers**: 15
- **Images**: 0
- **Entry** (`main`): PACAMAN_NIR_AND_LIAD_AI/PAcman/Graphics/Graphics/main.cpp

---

## 📄 License
Educational use. Add a proper license (MIT/Apache‑2.0) for distribution.

---

*Auto‑generated on 2025-10-30 12:51 UTC.*
