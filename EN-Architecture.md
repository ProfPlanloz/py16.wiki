[Deutsch](DE-Architektur) · [English](EN-Architecture) · [Wiki / Home](Home)

# Engine architecture

## System layers

```mermaid
flowchart TD
  U[Cartridge Python code] --> A[Public py16 API]
  A --> C[Core and runtime]
  A --> G[Graphics sprites maps Mode 7]
  A --> I[Input and controllers]
  A --> S[Audio tracker samples]
  C --> T[Shared state]
  G --> T
  I --> T
  S --> T
  T --> P[Pygame]
  T --> F[Cartridge file and PDF]
  E[Built-in editors] --> T
```

`__init__.py` exports the public API, `core.py` contains the main loop, and `state.py` holds mutable state. `cart.py` and `cart_runtime.py` handle saving and switching. This diagram is conceptual, not an exact import graph.

## One frame

```mermaid
flowchart TD
  A[Events and input] --> B{Editor or game?}
  B -->|Game| C[update]
  B -->|Editor| D[Editor logic]
  C --> E[draw]
  D --> F[Draw editor]
  E --> G[Display and frame limit]
  F --> G
  G --> A
```

`init()` sets initial data; `update()` changes game state and `draw()` renders it. 60 FPS is a target, not a guaranteed clock. The actual core also handles audio, cartridge switching and recording. Measure with `py16.fps()`. `py16.t()` returns frames, not seconds.

## Design rules

- Keep game logic independent of rendering where possible.
- Make `init()` repeatable: reset scores, lists and time on restart.
- Prefer public drawing APIs over direct state mutation.
- Package multi-file projects with [PY16 Archiv](EN-Archive) and test separately.
- Cartridges execute ordinary Python without a sandbox; [safety rules](EN-Safety) also apply in development.

---

Source: [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py) · [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [state.py](https://github.com/ProfPlanloz/py16/blob/main/py16/state.py) · [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_runtime.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_runtime.py)
