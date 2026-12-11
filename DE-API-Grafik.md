[Deutsch](DE-API-Grafik) · [English](EN-API-Graphics) · [Wiki / Home](Home)

# API: Grafik

Koordinaten beziehen sich auf Pixel; (0, 0) liegt oben links. Rechtecke verwenden Breite und Höhe, keine Endkoordinaten. Farben sind Palettenindizes 0–255.

| `py16` API | Beschreibung |
| --- | --- |
| `cls(color_index=0)` | Bildschirm bzw. aktiven Viewport löschen. |
| `pset(x, y, color_index)` | Pixel setzen. |
| `pget(x, y)` | Palettenindex eines Pixels lesen. |
| `rect(x, y, w, h, color_index)` | Rechteckumriss. |
| `rectfill(x, y, w, h, color_index)` | Gefülltes Rechteck. |
| `line(x0, y0, x1, y1, color_index)` | Linie zwischen Punkten. |
| `circ(x, y, r, color_index)` | Kreisumriss. |
| `circfill(x, y, r, color_index)` | Gefüllter Kreis. |
| `text(string, x, y, color_index=7, upper=True)` | Text im 3×5-Font. upper=True wandelt in Großbuchstaben um. |
| `camera(x=0, y=0)` | Weltposition am linken oberen Rand des Viewports festlegen. |
| `clip(x=None, y=None, w=None, h=None)` | Zeichenbereich begrenzen; ohne Argumente zurücksetzen. |
| `pal(c0=None, c1=None)` | Farbindex c0 als c1 darstellen; ohne Argumente zurücksetzen. |
| `palt(color_index=None, transparent=True)` | Transparenz setzen; ohne Argumente nur Index 0 transparent. |
| `blend_mode(mode="normal", alpha=128)` | normal, add, sub oder alpha; Alpha 0–255. |

## Beispiel

Datei: [examples/wiki/api_graphics.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_graphics.py)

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

Nicht jede Zeichenprimitive implementiert jeden Blend-Modus gleich. Verwende für Blend-Effekte bevorzugt gefüllte Formen und prüfe das Ergebnis.

Siehe auch: [API-Referenz](DE-API) · [API: Sprites, Maps und Flags](DE-API-Sprites-Maps) · [Kamera, Scrolling und Parallax](DE-Kamera)

---

Quellcode: [graphics.py](https://github.com/ProfPlanloz/py16/blob/main/py16/graphics.py)
