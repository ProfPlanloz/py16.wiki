[Deutsch](DE-Erstes-Spiel) · [English](EN-First-Game) · [Wiki / Home](Home)

# Your first game

This small example moves a square with the arrow keys. [Install the console](EN-Installation) first.

## 1. Create the code

Save the following code as `my_game.py`:

File: [examples/wiki/first_game.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/first_game.py)

```python
import py16

x, y = 124, 108

def init():
    global x, y
    x, y = 124, 108

def update():
    global x, y
    if py16.btn('left'):
        x -= 1
    if py16.btn('right'):
        x += 1
    if py16.btn('up'):
        y -= 1
    if py16.btn('down'):
        y += 1
    x = max(0, min(248, x))
    y = max(0, min(216, y))

def draw():
    py16.cls(0)
    py16.rectfill(x, y, 8, 8, 11)
    py16.text('PY16', 4, 4, 7)

py16.run(update, draw, init)
```

## 2. Run

```bash
python my_game.py
```

## 3. Understand the game loop

- `init()` sets the initial values.
- `update()` processes input and updates the position.
- `draw()` redraws the screen.
- `btn()` checks whether a key is held. `cls()` clears the screen, `rectfill()` draws a filled rectangle and `text()` draws text.

Coordinates start at (0, 0) in the top-left corner. X increases to the right, Y increases downward.

Press F6 to edit the code, F9 to run it again and F5 to save a cartridge. For the PDF version, see [Cartridges](EN-Cartridges).

Find more functions in the project's [API overview](https://github.com/ProfPlanloz/py16/blob/main/README.md#api-overview).


Continue to the [learning path with six game projects](EN-Tutorials).
