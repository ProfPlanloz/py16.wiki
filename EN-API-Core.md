[Deutsch](DE-API-Kern) · [English](EN-API-Core) · [Wiki / Home](Home)

# API: Core, math and time

Call these functions through `import py16`. `init` runs on startup, `update` handles game logic and `draw` renders a frame.

| `py16` API | Description |
| --- | --- |
| `run(update_func=None, draw_func=None, init_func=None)` | Starts the main loop; with no callbacks, uses the BIOS/boot system. Always pass both `update_func` and `draw_func`: if either is missing, the console switches to the BIOS. |
| `toggle_fullscreen()` | Toggles windowed/fullscreen display. |
| `rnd(max_val=1.0)` | Random float between 0 and max_val. |
| `flr(val)` | Round down (including negative numbers). |
| `ceil(val)` | Round up. |
| `abs_(val)` | Absolute value. |
| `mid(a, b, c)` | Median of three values. |
| `sin(val), cos(val)` | Sine/cosine; radians. |
| `atan2(y, x)` | Vector angle in radians. |
| `sqrt(val)` | Square root. |
| `t()` | Frames since startup, not seconds. |
| `fps()` | Current averaged frame rate. |

## Example

File: [examples/wiki/api_core.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_core.py)

```python
import py16

def draw():
    py16.cls(0)
    x = 128 + int(60 * py16.sin(py16.t() / 30))
    py16.circfill(x, 112, 6, 8)
    py16.text(str(int(py16.fps())), 4, 4)

def update():
    pass  # this example has no game logic

py16.run(update, draw)
```

Constants: `WIDTH`, `HEIGHT`, `FPS`, `SCALE`, `PALETTE`, `SHEET_SIZE`, `SPRITES_PER_ROW`, `SPRITE_PIX`, `MAP_W`, `MAP_H`. Use `FPS` as the target rate, not a measured value.

See also: [API reference](EN-API) · [Your first game](EN-First-Game) · [Engine architecture](EN-Architecture)

---

Source code: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [mathx.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mathx.py) · [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py)
