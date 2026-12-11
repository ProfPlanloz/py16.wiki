[Deutsch](DE-Mode7-Fortgeschritten) · [English](EN-Advanced-Mode7) · [Wiki / Home](Home)

# Advanced Mode 7

The [racing tutorial](EN-Mode7-Racer) shows the basic setup. Mode 7 projects one map layer as a perspective ground plane; it does not simulate vehicles or collisions.

## Projection parameters

| Parameter | Effect |
| --- | --- |
| `cam_x`, `cam_y` | Camera world pixels |
| `angle` | Radians; 0 looks toward +X |
| `horizon_y` | Horizon screen row |
| `cam_height` | Height above ground |
| `focal_length` | Smaller values = wider field of view |
| `layer` | Texture from map layer 0–3 |

Ground sampling wraps outside map bounds. Constrain the vehicle in game logic. Draw HUD after the ground effect. Reset the normal camera before rendering.

```python
import py16

def draw_ground(x, y, angle):
    py16.camera()
    py16.cls(12)
    horizon = 72
    rows = py16.HEIGHT - horizon
    offsets = py16.mode7_wave(rows, py16.t(), amplitude=1.5)
    py16.mode7(x, y, angle, horizon_y=horizon, cam_height=24,
               focal_length=56, sky_color=12, scanline_offsets_x=offsets)
    py16.text('SPEED', 8, 8)
```

`mode7_earthquake()` returns X/Y offsets; `mode7_tunnel()` and `mode7_curve()` return angular offsets. Arrays must match the number of rows below the horizon. The effect does not change the vehicle's physical position.

## Track data from Studio

`track.json` contains `surface_rows[y][x]`, checkpoints, waypoints and starting points. Use `int(x)//8` and `int(y)//8` for nonnegative world positions. Check bounds before access. Define grip, speed and boost in your own game logic. Studio headings are degrees; `mode7()` expects radians (`math.radians`).

NumPy is recommended for smooth rendering. The Python fallback is slower. See [Studio tracks](EN-Studio-Objects-Tracks) and [debugging](EN-Debugging).

---

Source: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py)
