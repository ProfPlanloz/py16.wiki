[Deutsch](DE-API-Eingabe) · [English](EN-API-Input) · [Wiki / Home](Home)

# API: Input and gamepads

`btn` detects held buttons; `btnp` detects a new press. Player 0 combines all input sources; player 1 falls back to keyboard if no controllers are connected.

| `py16` API | Description |
| --- | --- |
| `btn(key_name, player=0)` | Button held? |
| `btnp(key_name, player=0)` | Newly pressed this frame? |
| `mouse_x(), mouse_y()` | Mouse position in logical pixels. |
| `mouse_btn(idx=0)` | Mouse held: 0 left, 1 middle, 2 right. |
| `mouse_btnp(idx=0)` | Mouse newly pressed. |
| `player_connected(player)` | Controller in slot 1–4? |
| `player_count()` | Number of assigned controller players. |
| `player_name(player)` | Controller name or None. |
| `num_controllers()` | Number of connected controllers. |

## Example

File: [examples/wiki/api_input.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_input.py)

```python
import py16
x = 100

def update():
    global x
    if py16.btn('left', player=1): x -= 2
    if py16.btn('right', player=1): x += 2
    x = max(0, min(248, x))
    if py16.btnp('z', player=1): py16.tone(440, 100)

def draw():
    py16.cls(0)
    py16.rectfill(x, 100, 8, 8, 8)

py16.run(update, draw)
```

Documented logical names: `up`, `down`, `left`, `right`, `z`, `x`, `a`, `s`, `space`, `enter`, `shift`. `MAX_PLAYERS` gives the supported player count.

See also: [API reference](EN-API) · [Tutorial: Local multiplayer](EN-Multiplayer) · [Playing & controls](EN-Playing)

---

Source code: [input.py](https://github.com/ProfPlanloz/py16/blob/main/py16/input.py) · [controller.py](https://github.com/ProfPlanloz/py16/blob/main/py16/controller.py)
