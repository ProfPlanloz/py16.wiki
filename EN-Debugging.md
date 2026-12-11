[Deutsch](DE-Debugging) · [English](EN-Debugging) · [Wiki / Home](Home)

# Performance and debugging

At 60 FPS, an entire frame has about 16.7 ms on average. Measure before optimizing: rendering, input, audio and engine overhead all share this budget. `py16.fps()` reports the averaged actual value, not the target.

File: [examples/wiki/frame_timing.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/frame_timing.py)

```python
import py16
from time import perf_counter

last_ms = 0.0

def update():
    global last_ms
    start = perf_counter()
    # Put game logic here.
    last_ms = (perf_counter() - start) * 1000

def draw():
    py16.cls(0)
    py16.text('UPDATE MS: %.2f' % last_ms, 8, 8)
    py16.text('FPS: %.1f' % py16.fps(), 8, 16)

py16.run(update, draw)
```

This measurement covers only `update()`, not total frame time. Measure `draw()` separately, average the readings and then decide what to optimize.

## Common problems

| Symptom | Check / remedy |
| --- | --- |
| Stuttering with large map | Draw only visible tiles; recalculate BFS less often |
| Slow Mode 7 | Is NumPy installed? Compare with recording disabled |
| Missing sprite | Check ID, transparency, palette, atlas boundary and camera |
| Scrolling HUD | Reset camera before HUD |
| Music repeatedly restarts | Call `music()` only on transitions |
| SFX cut each other off | Default channel 4; explicitly choose 4–7 as needed |
| PDF export fails | Check optional PDF dependencies, file path and permissions |
| PNG sheet fails with NumPy | See known source bugs below |
| Mode 7 stops with `IndexError` | See known source bugs below |

## Known source bugs

Status: py-16 1.2 (main).

### NumPy PNG import in `sprites.py`

In `sprites.py`, `_load_numpy()` computes `dist` but then calls `idx = d.argmin(-1)`. `d` is undefined there. `load_spritesheet()` catches exceptions and prints them. The proposed engine correction is `idx = dist.argmin(-1)`. It has **not** been applied to the repository or runtime-tested. Until corrected, use the F1 editor or Studio native export instead of this NumPy PNG loading path.

### Mode 7 with NumPy: `IndexError: index 128`

In `mode7.py`, `_render_numpy()` wraps map coordinates with `_np.mod()` in `float32`. For tiny negative values this returns exactly `1024.0` instead of `0`, so the tile index becomes 128, outside the map. The fix converts to integers first and then applies the modulo:

```python
map_x = _np.floor(map_x).astype(_np.int32) % map_w_px
map_y = _np.floor(map_y).astype(_np.int32) % map_h_px
```

Until it is fixed, Mode 7 runs correctly without NumPy, using the slower Python path.

## Reporting a bug

Record engine version/commit, Python and Pygame versions, OS, launch command, expected and actual behavior, and a minimal reproduction. Remove personal paths and secrets from logs. Report at [Issues](https://github.com/ProfPlanloz/py16/issues). F12 returns to BIOS according to the core if the event loop is still running; a blocking Python script may require restarting.

See also: [Best practices and programming conventions](EN-Best-Practices) · [Testing your own cartridges](EN-Cartridge-Tests) · [Safety & help](EN-Safety)

---

Source: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [mathx.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mathx.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py)
