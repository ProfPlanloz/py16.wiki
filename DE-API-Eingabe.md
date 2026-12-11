[Deutsch](DE-API-Eingabe) · [English](EN-API-Input) · [Wiki / Home](Home)

# API: Eingabe und Gamepads

`btn` ist für gehaltene Tasten, `btnp` für einmalige Aktionen beim Drücken. Spieler 0 fasst alle Eingabequellen zusammen; Spieler 1 fällt auf die Tastatur zurück, wenn keine Controller verbunden sind.

| `py16` API | Beschreibung |
| --- | --- |
| `btn(key_name, player=0)` | Taste/Knopf gehalten? |
| `btnp(key_name, player=0)` | In diesem Frame neu gedrückt? |
| `mouse_x(), mouse_y()` | Mausposition in logischen Pixelkoordinaten. |
| `mouse_btn(idx=0)` | Maustaste gehalten: 0 links, 1 Mitte, 2 rechts. |
| `mouse_btnp(idx=0)` | Maustaste neu gedrückt. |
| `player_connected(player)` | Controller in Slot 1–4 vorhanden? |
| `player_count()` | Anzahl zugewiesener Controller-Spieler. |
| `player_name(player)` | Controllername oder None. |
| `num_controllers()` | Anzahl verbundener Controller. |

## Beispiel

Datei: [examples/wiki/api_input.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_input.py)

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

Bekannte logische Tastennamen: `up`, `down`, `left`, `right`, `z`, `x`, `a`, `s`, `space`, `enter`, `shift`. `MAX_PLAYERS` gibt die unterstützte Spielerzahl an.

Siehe auch: [API-Referenz](DE-API) · [Tutorial: Lokaler Multiplayer](DE-Multiplayer) · [Spielen & Steuerung](DE-Spielen)

---

Quellcode: [input.py](https://github.com/ProfPlanloz/py16/blob/main/py16/input.py) · [controller.py](https://github.com/ProfPlanloz/py16/blob/main/py16/controller.py)
