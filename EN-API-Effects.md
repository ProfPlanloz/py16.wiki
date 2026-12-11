[Deutsch](DE-API-Effekte) · [English](EN-API-Effects) · [Wiki / Home](Home)

# API: Mode 7, scanlines and viewports

Mode 7 projects a tilemap as a perspective ground plane. Scanlines alter screen rows after drawing; viewports split the display.

| `py16` API | Description |
| --- | --- |
| `mode7(cam_x, cam_y, angle, horizon_y=64, cam_height=32.0, focal_length=64.0, sky_color=None, scanline_angles=None, scanline_offsets_x=None, scanline_offsets_y=None, layer=0)` | Ground projection; angle in radians, layer 0–3. |
| `mode7_wave(n_rows, time, amplitude=4.0, frequency=0.3, speed=2.0)` | Per-row X offsets. |
| `mode7_earthquake(n_rows, time, amplitude=2.0, decay=True)` | X/Y offsets for shaking. |
| `mode7_tunnel(n_rows, twist=0.5)` | Angle offsets for tunnel. |
| `mode7_curve(n_rows, time, curvature=0.3, period=80.0)` | Angle offsets for curves. |
| `scanline_apply(x_offsets=None, wrap=False, fill_color=0)` | Shift screen rows horizontally. |
| `scanline_wave(time, amplitude=4.0, frequency=0.1, speed=2.0, y_start=0, y_end=None)` | Sine wave. |
| `scanline_jitter(amplitude=2, seed=None, y_start=0, y_end=None)` | Random row jitter. |
| `scanline_lens(center_y, strength=8.0, radius=40, y_start=0, y_end=None)` | Lens distortion. |
| `scanline_interlace(odd_offset=1, even_offset=-1, y_start=0, y_end=None)` | Alternating row shift. |
| `scanline_pinch(time, amplitude=2.0, period=60.0, y_start=0, y_end=None)` | Pulsing distortion. |
| `split_layout(mode="full")` | full, horizontal, vertical, quad. |
| `viewport(idx=0)` | 0 = full screen, 1–4 = player view. |
| `for_each_player(callback, n=None)` | Call callback for each player viewport. |
| `viewport_rect(idx=None)` | Viewport rectangle (x,y,w,h). |
| `num_viewports()` | Number of player viewports. |
| `viewport_local(x, y, idx=None)` | Convert local pixels into world coordinates. |

## Example

File: [examples/wiki/api_effects.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_effects.py)

```python
import py16

def draw():
    py16.cls(0)
    py16.rectfill(20, 80, 180, 90, 12)
    offsets = py16.scanline_wave(py16.t(), amplitude=4, y_start=80)
    py16.scanline_apply(offsets, wrap=False)
    py16.text("WAVE", 8, 8)

def update():
    pass  # this example has no game logic

py16.run(update, draw)
```

Mode 7 helpers expect `n_rows = py16.HEIGHT - horizon_y`; screen scanline helpers refer to the full screen. Draw the HUD after the scanline effect.

See also: [API reference](EN-API) · [Tutorial: Mode 7](EN-Mode7) · [Tutorial: Particles and scanlines](EN-Visual-Effects) · [Tutorial: Local multiplayer](EN-Multiplayer)

---

Source code: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py) · [scanlines.py](https://github.com/ProfPlanloz/py16/blob/main/py16/scanlines.py) · [splitscreen.py](https://github.com/ProfPlanloz/py16/blob/main/py16/splitscreen.py)
