[Deutsch](DE-Mode7) · [English](EN-Mode7) · [Wiki / Home](Home)

# Tutorial: Mode 7

Mode 7 erzeugt aus einer Tilemap einen perspektivischen Boden, beispielsweise für Rennspiele. Es ist kein vollständiger 3D-Renderer und bringt keine Fahrphysik oder Kollisionslogik mit.

Installiere die schnellen optionalen Abhängigkeiten (`pip install "py-16[fast]"`, sofern das Paket verfügbar ist; alternativ `pip install numpy`). Das Beispiel erzeugt seine eigenen Tiles und ein Schachbrettmuster. Speichere es als Python-Datei und starte es.

Datei: [examples/wiki/mode7_basics.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/mode7_basics.py)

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

## Parameter ausprobieren

- `horizon_y`: Höhe des Horizonts; kleinerer Wert lässt mehr Platz für den Boden.
- `cam_height` und `focal_length`: perspektivische Skalierung.
- `angle`: Rotation in Radiant; `cam_x/cam_y`: Weltpixel.
- `layer=0`: Map-Layer als Bodentextur.

Für einen Wellen-Effekt ergänze im Draw-Callback:

```python
n = py16.HEIGHT - 64
wave = py16.mode7_wave(n, py16.t(), amplitude=3)
py16.mode7(512, 512, 0, horizon_y=64,
           scanline_offsets_x=wave)
```

Zeichne HUD und Fahrzeug nach dem Boden. Für Rennstrecken kannst du [PY16 Studio](DE-Studio) verwenden; Streckenmetadaten müssen von deinem Spiel interpretiert werden. [API: Effekte](DE-API-Effekte).

---

Quellcode: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
