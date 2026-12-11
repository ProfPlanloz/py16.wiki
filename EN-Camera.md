[Deutsch](DE-Kamera) · [English](EN-Camera) · [Wiki / Home](Home)

# Camera, scrolling and parallax

World coordinates remain unchanged while the view scrolls. In normal fullscreen rendering, `screen_x = world_x - camera_x`. A 128×128 map of 8-pixel tiles covers 1024×1024 world pixels. The visible area is 256×224.

```mermaid
flowchart LR
  W[World 1024 x 1024] --> K[Camera position]
  K --> V[View 256 x 224]
  V --> H[HUD without camera]
```

In this example the camera follows the character and is clamped to 0–768. Draw only visible tiles: 32 columns for an aligned camera, up to 33 for a sub-tile offset. Background objects move at one quarter camera speed, the map at full speed. This is parallax, not an automatic engine feature.

## Draw order

1. Reset camera, draw background.
2. Draw distant layers with smaller offsets.
3. Set main camera, draw visible map and character.
4. Draw foreground, reset camera, draw HUD.

`draw_map()` takes the source region in tile coordinates and the destination in world pixels. Do not accidentally draw the HUD with the world camera. For splitscreen, use [viewport coordinates](EN-Multiplayer) instead.

Test: Travel to both world boundaries, observe smooth movement and verify that the text stays fixed.

## Complete example

File: [examples/wiki/parallax.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/parallax.py)

```python
import py16

x = 128
WORLD_W = 1024


def init():
    for j in range(8):
        for i in range(8):
            py16.sset(8+i, j, 3 if j < 2 else 4)
    for tx in range(128):
        for ty in range(22, 28):
            py16.mset(tx, ty, 1, layer=0)


def update():
    global x
    x += 2 * (int(py16.btn('right')) - int(py16.btn('left')))
    x = max(0, min(WORLD_W-8, x))


def draw():
    cam = max(0, min(WORLD_W-256, x-124))
    py16.camera()
    py16.cls(12)
    # Repeating scenery in screen coordinates, at one quarter camera speed.
    for i in range(4):
        px = i*96 - (cam//4 % 96)
        py16.rectfill(px, 96, 48, 80, 5)
    py16.camera(cam, 0)
    first = cam//8
    py16.draw_map(first, 0, first*8, 0, min(33, 128-first), 28, layer=0)
    py16.rectfill(x, 168, 8, 8, 8)
    py16.camera()
    py16.text('CAMERA: '+str(cam), 8, 8)


if __name__ == '__main__':
    py16.run(update, draw, init)
```

---

Source: [graphics.py](https://github.com/ProfPlanloz/py16/blob/main/py16/graphics.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py) · [splitscreen.py](https://github.com/ProfPlanloz/py16/blob/main/py16/splitscreen.py)
