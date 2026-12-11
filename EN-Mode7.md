[Deutsch](DE-Mode7) · [English](EN-Mode7) · [Wiki / Home](Home)

# Tutorial: Mode 7

Mode 7 projects a tilemap into a perspective ground plane, useful for racing games. It is not a full 3D renderer and provides no driving physics or collision logic.

Install the optional acceleration dependencies (`pip install "py-16[fast]"` if the package is available; alternatively `pip install numpy`). The example generates its own tiles and checkerboard. Save it as a Python file and run it.

File: [examples/wiki/mode7_basics.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/mode7_basics.py)

```python
import py16

def init():
    for y in range(8):
        for x in range(8):
            py16.sset(8+x, y, 11 if (x+y)%2 else 3)
            py16.sset(16+x, y, 5)
    for y in range(128):
        for x in range(128):
            py16.mset(x, y, 2 if (x//4+y//4)%2 else 1)

def draw():
    py16.cls(12)
    py16.mode7(512, 512, py16.t()/100,
               horizon_y=64, sky_color=12)
    py16.text("MODE 7", 8, 8, 7)

def update():
    pass  # this example has no game logic

py16.run(update, draw, init)
```

## Experiment with parameters

- `horizon_y`: horizon height; lower values leave more room for the ground.
- `cam_height` and `focal_length`: perspective scaling.
- `angle`: rotation in radians; `cam_x/cam_y`: world pixels.
- `layer=0`: map layer used as ground texture.

For a wave effect, add to the draw callback:

```python
n = py16.HEIGHT - 64
wave = py16.mode7_wave(n, py16.t(), amplitude=3)
py16.mode7(512, 512, 0, horizon_y=64,
           scanline_offsets_x=wave)
```

Draw HUD and vehicle after the ground. For race tracks use [PY16 Studio](EN-Studio); track metadata must be interpreted by your game. [Effects API](EN-API-Effects).

---

Source code: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
