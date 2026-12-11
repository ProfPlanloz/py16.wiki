[Deutsch](DE-API-Kern) · [English](EN-API-Core) · [Wiki / Home](Home)

# API: Kern, Mathematik und Zeit

Alle Funktionen werden über `import py16` aufgerufen. `init` wird beim Start aufgerufen, `update` verarbeitet Spiellogik und `draw` zeichnet den Frame.

| `py16` API | Beschreibung |
| --- | --- |
| `run(update_func=None, draw_func=None, init_func=None)` | Startet die Hauptschleife; ohne Callbacks wird das BIOS/Boot-System verwendet. Übergib immer `update_func` und `draw_func`: Fehlt eine davon, wechselt die Konsole ins BIOS. |
| `toggle_fullscreen()` | Wechselt zwischen Fenster und Vollbild. |
| `rnd(max_val=1.0)` | Zufallszahl als Float zwischen 0 und max_val. |
| `flr(val)` | Abrunden (auch bei negativen Zahlen). |
| `ceil(val)` | Aufrunden. |
| `abs_(val)` | Betrag. |
| `mid(a, b, c)` | Mittlerer Wert der drei Zahlen. |
| `sin(val), cos(val)` | Sinus/Kosinus; Winkel in Radiant. |
| `atan2(y, x)` | Winkel des Vektors in Radiant. |
| `sqrt(val)` | Quadratwurzel. |
| `t()` | Seit Start vergangene Frames, nicht Sekunden. |
| `fps()` | Gemittelte aktuelle Bildrate. |

## Beispiel

Datei: [examples/wiki/api_core.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_core.py)

```python
import py16

def draw():
    py16.cls(0)
    x = 128 + int(60 * py16.sin(py16.t() / 30))
    py16.circfill(x, 112, 6, 8)
    py16.text(str(int(py16.fps())), 4, 4)

def update():
    pass  # this example has no game logic

py16.run(update, draw)
```

Konstanten: `WIDTH`, `HEIGHT`, `FPS`, `SCALE`, `PALETTE`, `SHEET_SIZE`, `SPRITES_PER_ROW`, `SPRITE_PIX`, `MAP_W`, `MAP_H`. Verwende `FPS` als Zielrate, nicht als Messwert.

Siehe auch: [API-Referenz](DE-API) · [Dein erstes Spiel](DE-Erstes-Spiel) · [Engine-Architektur](DE-Architektur)

---

Quellcode: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [mathx.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mathx.py) · [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py)
