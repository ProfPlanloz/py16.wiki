[Deutsch](DE-Erstes-Spiel) · [English](EN-First-Game) · [Wiki / Home](Home)

# Dein erstes Spiel

Dieses kleine Beispiel bewegt ein Quadrat mit den Pfeiltasten. Installiere zuvor die [Konsole](DE-Installation).

## 1. Code erstellen

Speichere den folgenden Code als `mein_spiel.py`:

Datei: [examples/wiki/first_game.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/first_game.py)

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

## 2. Starten

```bash
python mein_spiel.py
```

## 3. Den Spielablauf verstehen

- `init()` setzt die Startwerte.
- `update()` verarbeitet Eingaben und aktualisiert die Position.
- `draw()` zeichnet das Bild neu.
- `btn()` fragt ab, ob eine Taste gehalten wird. `cls()` löscht den Bildschirm, `rectfill()` zeichnet eine Fläche und `text()` schreibt Text.

Die Koordinaten starten links oben bei (0, 0). X wächst nach rechts, Y nach unten.

Drücke F6, um den Code zu bearbeiten, F9 zum erneuten Ausführen und F5 zum Speichern als Cartridge. Für die PDF-Version siehe [Cartridges](DE-Cartridges).

Weitere Funktionen findest du in der [API-Übersicht des Projekts](https://github.com/ProfPlanloz/py16/blob/main/README.md#api-overview).


Weiter zum [Lernpfad mit sechs Spielprojekten](DE-Tutorials).
