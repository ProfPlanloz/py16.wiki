[Deutsch](DE-Multiplayer) · [English](EN-Multiplayer) · [Wiki / Home](Home)

# Tutorial: Local multiplayer

PY16 supports up to four controllers and separate cameras. A viewport is just a portion of the display; game state and rules remain in your code. This example shows two independently movable dots.

File: [examples/wiki/multiplayer.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/multiplayer.py)

```python
import py16
positions = [64, 64]

def update():
    for i in range(2):
        if py16.btn('left', player=i+1): positions[i] -= 2
        if py16.btn('right', player=i+1): positions[i] += 2
        positions[i] = max(4, min(123, positions[i]))

def draw():
    py16.split_layout("horizontal")
    for i in range(2):
        py16.viewport(i+1)
        py16.camera()
        py16.cls(0)
        x, y = py16.viewport_local(positions[i], 100)
        py16.circfill(x, y, 4, 8+i)
        x, y = py16.viewport_local(4, 4)
        py16.text(f"P{i+1}", x, y)
    py16.viewport(0)
    py16.camera()
    py16.line(128, 0, 128, 223, 7)

py16.run(update, draw)
```

`horizontal` puts two views side by side, `vertical` stacks them, `quad` creates four. `viewport_local` converts local pixels into world coordinates so labels remain correct with camera movement. Return to `viewport(0)` for a shared HUD. Connect a second controller for player 2; without controllers, only player 1 has keyboard fallback. See [input](EN-API-Input) and [viewports](EN-API-Effects).

---

Source code: [splitscreen.py](https://github.com/ProfPlanloz/py16/blob/main/py16/splitscreen.py) · [controller.py](https://github.com/ProfPlanloz/py16/blob/main/py16/controller.py)
