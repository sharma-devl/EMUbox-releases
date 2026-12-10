# EMUbox (v1.0)

EMUbox is a 3D C++ / OpenGL physics sandbox for classical mechanics up to Newton's laws. Instead of hard-coded physics presets, you create named mathematical containers (scalars, vectors, and 3x3 tensors) and write plain-text equations connecting them; EMUbox solves dependencies, evaluates time-based integrals and derivatives with a fixed-step RK4 integrator, and renders the motion live in 3D.

## Features (Release 1: Classical Mechanics up to Newton's Laws)

- **Containers**: Create **Scalar**, **Vector**, and **3x3 Tensor** containers in two roles: **Fixed** (numeric constant) or **Variable** (start value plus one live equation).
- **Live Equations & RK4 Time Simulation**:
  - Built-in operators and functions: arithmetic (`+`, `-`, `*`, `/`, `^`), comparisons and conditionals (`if(c, a, b)`), trigonometry (`sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`), `sqrt`, `abs`, `floor`, `round`, `sign`, `min`, `max`, `exp`, `ln`, `log`.
  - Vector & tensor math: `mag(v)`, `dot(a, b)`, `cross(a, b)`, `trace(T)`, `det(T)`, `transpose(T)`, `inverse(T)`, plus matrix-vector and matrix-matrix multiplication.
  - Time & calculus: simulation time `t`, `integral(x)`, and `derivative(x)` using deterministic fixed-step RK4 integration with timeline scrubbing, Play/Pause/Stop, and adjustable start/end time.
  - Table lookups (`lookup`, `table`) against JSON data files in `data/`.
- **Equation Editor & Math Preview**: Autocomplete (`Ctrl+Space`), ribbon function insert, color-coded container names (blue known, red unknown), and a formatted mathematical preview (stacked fractions, superscripts, roots, and integrals) while keeping plain text as the stored equation.
- **Object Hierarchy & Linked Scenes**:
  - Attach containers to parent containers so positions and vectors move together in 3D (for example, velocity and acceleration vectors riding on a moving mass).
  - Link a parent `.ebox` scene (such as `examples/world.ebox` providing `g`) into child scenes (`examples/projectile.ebox`), displaying inherited containers as read-only in red and updating live.
  - Merge `.ebox` scenes into the active tab with automatic unique renaming.
- **Units & Undo/Redo**: Unit expressions from `data/units.json` (`m`, `cm`, `mm`, `km`, `kg`, `g`, `s`, `ms`, `min`, `h`, `rad`, `deg`, `N`) with dimensional mismatch warnings (`[U!]`), 50-step Undo/Redo, and `.ebox` JSON save/load.
- **C++ Extensions**: Register custom equation functions by adding `.cpp` files in `extensions/` (such as `double2(x)` in `extensions/demo.cpp`).

## Quick Start

1. Launch `EMUbox.exe` (or open `examples/world.ebox` and `examples/projectile.ebox` via **File > Open** to explore a ready-made projectile motion scene).
2. Click **Scalar**, **Vector**, or **Tensor** in the **Home > Add** ribbon (or press `A`) to create containers—for example, a Fixed vector `g = (0, -9.8, 0)` or a Fixed scalar `m = 2`.
3. Select a **Variable** container in the Inspector, enter an equation in its equation box (such as `(14.142, 14.142, 0) + integral(g)` for velocity `v`, and `integral(v)` for position `r`), and press `Enter` or `Tab`.
4. Optionally set a container's **Parent** in the Inspector so objects ride together in 3D.
5. Click **Play** in the **Simulation** ribbon to run the simulation, drag the timeline bar to scrub time, or click **Stop** to reset to the start time.

## Shortcuts

### File & Tabs
- `Ctrl+N` — New simulation tab
- `Ctrl+O` — Open `.ebox` file
- `Ctrl+S` — Save simulation
- `Ctrl+Shift+S` — Save simulation as...

### Editing & Equation Box
- `A` — Open Add Container dialog
- `Del` — Delete selected container
- `Ctrl+Z` — Undo
- `Ctrl+Y` / `Ctrl+Shift+Z` — Redo
- `Ctrl+Space` — Open full function/container suggestions popup
- `Up` / `Down` — Navigate suggestion list
- `Tab` / `Enter` — Accept suggestion or apply equation
- `Esc` — Close topmost popup, dismiss suggestions, or deselect

### 3D Viewport
- **Middle-drag** — Orbit camera
- **Shift + Middle-drag** — Pan camera
- **Scroll wheel** — Zoom camera
- **Left-click** — Select container or drag position/vector gizmos
- **Right-click** — Viewport context menu (Add, Snap to Centre, Snap to Grid, Undo/Redo, Delete)
- **Hold `Ctrl` while dragging** — Temporarily toggle grid snap
- `F11` — Toggle fullscreen

## Requirements

- **OS**: Windows 10 / 11 (64-bit)
- **Graphics**: GPU with OpenGL 3.3 Core Profile support
- **Runtime**: Microsoft Visual C++ Redistributable (x64)

## Build from Source

- **IDE / Compiler**: Visual Studio 2026 (`PlatformToolset` `v145`, C++20, `x64`)
- **External Libraries** (expected in `C:\OpenGL`):
  - GLFW (`C:\opengl\glfw-3.5.1.bin.WIN64`)
  - GLAD (`C:\opengl\include`, `C:\OpenGL\src\gl.c`)
  - GLM (`C:\opengl\include`)
  - Dear ImGui (`C:\opengl\imgui`, `C:\opengl\imgui\backends`)
  - nlohmann/json (`C:\opengl\include\nlohmann\json.hpp`)
- **Build commands** (from repo root):
  - Debug (default): `powershell -ExecutionPolicy Bypass -File tools/build.ps1`
  - Release: `powershell -ExecutionPolicy Bypass -File tools/build.ps1 -Configuration Release`
- **Headless self-tests** (from repo root):
  - `x64\Release\EMUbox.exe --selftest`

## Known Limits

- Release 1 models **points only** (particles, vectors, and 3x3 tensors attached to point positions); rigid-body geometry, rotational inertia dynamics, fluids, thermodynamics, and stress-strain are out of scope for v1.0.
- No collision detection, contact constraints, or discrete simulation events yet.
