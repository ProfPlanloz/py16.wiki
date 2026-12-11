[Deutsch](DE-Debugging) · [English](EN-Debugging) · [Wiki / Home](Home)

# Performance und Debugging

Bei 60 FPS stehen im Mittel rund 16,7 ms für einen gesamten Frame zur Verfügung. Miss zuerst, bevor du optimierst: Grafik, Eingabe, Audio und Engine-Overhead gehören zum Budget. `py16.fps()` meldet den geglätteten tatsächlichen Wert, nicht das Ziel.

Datei: [examples/wiki/frame_timing.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/frame_timing.py)

```python
import py16
from time import perf_counter

last_ms = 0.0

def update():
    global last_ms
    start = perf_counter()
    # Put game logic here.
    last_ms = (perf_counter() - start) * 1000

def draw():
    py16.cls(0)
    py16.text('UPDATE MS: %.2f' % last_ms, 8, 8)
    py16.text('FPS: %.1f' % py16.fps(), 8, 16)

py16.run(update, draw)
```

Dieser Messwert umfasst nur `update()`, nicht die gesamte Framezeit. Für getrennte Messungen `draw()` ebenfalls messen, Mittelwerte bilden und erst danach entscheiden.

## Häufige Probleme

| Symptom | Prüfung / Abhilfe |
| --- | --- |
| Ruckeln bei großer Map | Nur sichtbaren Tile-Ausschnitt zeichnen; BFS seltener aktualisieren |
| Mode 7 langsam | NumPy installiert? Mit und ohne Aufnahme vergleichen |
| Sprite fehlt | ID, Transparenz, Palette, Atlasgrenze und Kamera prüfen |
| HUD scrollt | Kamera vor HUD zurücksetzen |
| Musik wird ständig neu gestartet | `music()` nur bei Zustandswechsel aufrufen |
| SFX unterbrechen sich | Standardkanal 4; bei Bedarf Kanäle 4–7 explizit wählen |
| PDF-Export schlägt fehl | Optionale PDF-Abhängigkeiten, Dateipfad und Berechtigungen prüfen |
| PNG-Sheet lädt mit NumPy nicht | Siehe bekannte Quellcodefehler unten |
| Mode 7 bricht mit `IndexError` ab | Siehe bekannte Quellcodefehler unten |

## Bekannte Quellcodefehler

Stand: py-16 1.2 (main).

### NumPy-PNG-Import in `sprites.py`

In `sprites.py`, `_load_numpy()`, wird `dist` berechnet, aber anschließend `idx = d.argmin(-1)` aufgerufen. `d` ist dort nicht definiert. `load_spritesheet()` fängt Fehler ab und gibt sie in der Konsole aus. Die vorgeschlagene Korrektur im Engine-Code wäre `idx = dist.argmin(-1)`. Sie wurde im Repository **nicht** angewendet oder praktisch getestet. Bis zur Korrektur nutze den F1-Editor oder einen Studio-Nativexport statt dieses NumPy-PNG-Pfads.

### Mode 7 mit NumPy: `IndexError: index 128`

In `mode7.py`, `_render_numpy()`, rechnet `_np.mod()` die Kartenkoordinaten in `float32` zurück in die Karte. Bei sehr kleinen negativen Werten ergibt das genau `1024.0` statt `0`; der Tile-Index wird dann 128 und liegt außerhalb der Map. Die Korrektur rechnet erst ganzzahlig und dann modulo:

```python
map_x = _np.floor(map_x).astype(_np.int32) % map_w_px
map_y = _np.floor(map_y).astype(_np.int32) % map_h_px
```

Bis zur Korrektur läuft Mode 7 ohne NumPy fehlerfrei, dann über den langsameren Python-Pfad.

## Fehler melden

Notiere Engine-Version/Commit, Python- und Pygame-Version, Betriebssystem, Startbefehl, erwartetes und tatsächliches Ergebnis sowie eine minimale Reproduktion. Entferne persönliche Pfade oder Geheimnisse aus Logs. Melde den Fehler unter [Issues](https://github.com/ProfPlanloz/py16/issues). F12 führt laut Core zurück ins BIOS, sofern die Event-Schleife weiterläuft; bei einem blockierenden Python-Skript kann ein Neustart nötig sein.

Siehe auch: [Best Practices und Programmierkonventionen](DE-Best-Practices) · [Testverfahren für eigene Cartridges](DE-Cartridge-Tests) · [Sicherheit & Hilfe](DE-Sicherheit)

---

Quellcode: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [mathx.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mathx.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py)
