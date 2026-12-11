[Deutsch](DE-Spielzustand) · [English](EN-Game-State) · [Wiki / Home](Home)

# Tutorial: Menu, inventory and save state

This small example combines a menu, an inventory counter and a local JSON save. Enter switches from menu to game, Z collects an item, X saves, A loads, S returns to the menu. It stores data only, not executable code.

## Save strategy

The file lives separately from the cartridge and source in `~/.py16/tutorial-save.json`. Validate data when loading. A temporary file in the same directory is atomically replaced; errors leave the current game state intact. This example uses normal Python file access and targets the native console.


## Complete code

Save the code as `game_state.py`, or download the finished file via the link directly above the code. Run `python game_state.py`.

File: [examples/wiki/game_state.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/game_state.py)

```python
import json
from pathlib import Path
import os
import tempfile
import py16

SAVE = Path.home()/'.py16'/'tutorial-save.json'
scene, items, status = 'menu', 0, ''

def init():
    global scene, items, status
    scene, items, status = 'menu', 0, ''

def save():
    global status
    temp = None
    try:
        SAVE.parent.mkdir(parents=True, exist_ok=True)
        with tempfile.NamedTemporaryFile(mode='w', encoding='utf-8', dir=SAVE.parent, delete=False) as f:
            temp = Path(f.name)
            json.dump({'version': 1, 'items': items}, f)
        os.replace(temp, SAVE)
        status = 'SAVED'
    except OSError:
        status = 'SAVE ERROR'
    finally:
        if temp is not None:
            try:
                temp.unlink(missing_ok=True)
            except OSError:
                pass

def load():
    global items, status
    try:
        with SAVE.open(encoding='utf-8') as f:
            raw = f.read(4097)
        if len(raw) > 4096:
            raise ValueError('too large')
        data = json.loads(raw)
        if not isinstance(data, dict) or data.get('version') != 1:
            raise ValueError('bad version')
        value = data.get('items')
        if type(value) is not int or not 0 <= value <= 99:
            raise ValueError('bad count')
        items, status = value, 'LOADED'
    except (OSError, ValueError, RecursionError):
        status = 'NO VALID SAVE'

def update():
    global scene, items, status
    if scene == 'menu':
        if py16.btnp('enter'):
            scene = 'game'
        return
    if py16.btnp('z'):
        items = min(99, items+1)
    if py16.btnp('x'):
        save()
    if py16.btnp('a'):
        load()
    if py16.btnp('s'):
        scene = 'menu'

def draw():
    py16.cls(0)
    if scene == 'menu':
        py16.text('MY GAME', 104, 80, 11)
        py16.text('ENTER: START', 96, 100)
    else:
        py16.text('ITEMS: '+str(items), 8, 8, 10)
        py16.text('Z: COLLECT  X: SAVE  A: LOAD', 8, 24)
        py16.text('S: MENU', 8, 36)
        py16.text(status, 8, 56, 11)

if __name__ == '__main__':
    py16.run(update, draw, init)
```

## Verify

Collect five items, save, collect more, load: the count should return to five. Quit and restart the console; A should load the value again. An invalid JSON file should report an error rather than stop the game. Use a unique filename for each game and treat untrusted save files cautiously. [Safety](EN-Safety).
