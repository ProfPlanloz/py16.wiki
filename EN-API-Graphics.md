[Deutsch](DE-API-Grafik) · [English](EN-API-Graphics) · [Wiki / Home](Home)

# API: Graphics

Coordinates are pixels; (0, 0) is top-left. Rectangles use width and height, not end coordinates. Colors are palette indices 0–255.

| `py16` API | Description |
| --- | --- |
| `cls(color_index=0)` | Clear screen or active viewport. |
| `pset(x, y, color_index)` | Set a pixel. |
| `pget(x, y)` | Read a pixel palette index. |
| `rect(x, y, w, h, color_index)` | Rectangle outline. |
| `rectfill(x, y, w, h, color_index)` | Filled rectangle. |
| `line(x0, y0, x1, y1, color_index)` | Line between points. |
| `circ(x, y, r, color_index)` | Circle outline. |
| `circfill(x, y, r, color_index)` | Filled circle. |
| `text(string, x, y, color_index=7, upper=True)` | Text in the 3×5 font. upper=True converts to uppercase. |
| `camera(x=0, y=0)` | Set world position at viewport top-left. |
| `clip(x=None, y=None, w=None, h=None)` | Restrict drawing area; reset without arguments. |
| `pal(c0=None, c1=None)` | Display color c0 as c1; reset without arguments. |
| `palt(color_index=None, transparent=True)` | Set transparency; reset to index 0 only. |
| `blend_mode(mode="normal", alpha=128)` | normal, add, sub or alpha; alpha 0–255. |

## Example

File: [examples/wiki/api_graphics.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_graphics.py)

```python
import py16

def draw():
    py16.cls(0)
    py16.rect(8, 8, 240, 208, 7)
    py16.rectfill(24, 40, 80, 40, 12)
    py16.circfill(150, 100, 20, 8)
    py16.blend_mode("alpha", 100)
    py16.rectfill(135, 85, 50, 40, 10)
    py16.blend_mode()
    py16.text("PY16", 16, 16)

def update():
    pass  # this example has no game logic

py16.run(update, draw)
```

Not every drawing primitive implements every blend mode equally. Prefer filled shapes for blend effects and check the result.

See also: [API reference](EN-API) · [API: Sprites, maps and flags](EN-API-Sprites-Maps) · [Camera, scrolling and parallax](EN-Camera)

---

Source code: [graphics.py](https://github.com/ProfPlanloz/py16/blob/main/py16/graphics.py)
