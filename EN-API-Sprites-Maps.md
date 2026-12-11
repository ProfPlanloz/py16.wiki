[Deutsch](DE-API-Sprites-Maps) · [English](EN-API-Sprites-Maps) · [Wiki / Home](Home)

# API: Sprites, maps and flags

The sprite sheet contains 32 × 32 sprites of 8 × 8 pixels. IDs 0–1023 are row-major. Map coordinates are tiles; drawing positions are pixels.

| `py16` API | Description |
| --- | --- |
| `sset(x, y, color_index)` | Set a sprite-sheet pixel. |
| `sget(x, y)` | Read a sprite-sheet pixel. |
| `spr(sprite_id, x, y, w=1, h=1, flip_x=False, flip_y=False)` | Draw sprite; w/h in 8-pixel tiles. |
| `load_spritesheet(filename)` | Load PNG and quantize to palette. |
| `mset(cel_x, cel_y, sprite_id, layer=0)` | Set map tile on layer 0–3. |
| `mget(cel_x, cel_y, layer=0)` | Read sprite ID in map cell. |
| `mclear(layer=0)` | Clear layer to ID 0. |
| `draw_map(cel_x, cel_y, sx, sy, cel_w, cel_h, layer_flag=-1, layer=0)` | Draw map region; flag -1 = all, 0–7 = filter. |
| `fset(sprite_id, flag_index, value=True)` | Set sprite flag 0–7. |
| `fget(sprite_id, flag_index=None)` | Check flag or read flag byte without index. |

## Example

File: [examples/wiki/api_sprites_maps.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_sprites_maps.py)

```python
import py16

def init():
    for y in range(8):
        for x in range(8):
            py16.sset(8+x, y, 11)
    py16.fset(1, 0, True)
    for x in range(32):
        py16.mset(x, 20, 1, layer=0)

def draw():
    py16.cls(0)
    py16.draw_map(0, 0, 0, 0, 32, 28, layer=0)

def update():
    pass  # this example has no game logic

py16.run(update, draw, init)
```

`NUM_LAYERS` gives the number of layers. Flags belong to sprite IDs, not individual map cells. Collision detection is game logic.

---

Source code: [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)

**Known defect:** The NumPy PNG import contains an incorrect variable name in the reviewed source. See [debugging](EN-Debugging).
