[Deutsch](DE-API-Effekte) · [English](EN-API-Effects) · [Wiki / Home](Home)

# API: Mode 7, Scanlines und Viewports

Mode 7 projiziert eine Tilemap als perspektivische Bodenfläche. Scanlines verändern Bildschirmzeilen nach dem Zeichnen; Viewports teilen die Anzeige.

| `py16` API | Beschreibung |
| --- | --- |
| `mode7(cam_x, cam_y, angle, horizon_y=64, cam_height=32.0, focal_length=64.0, sky_color=None, scanline_angles=None, scanline_offsets_x=None, scanline_offsets_y=None, layer=0)` | Bodenprojektion; Winkel in Radiant, Layer 0–3. |
| `mode7_wave(n_rows, time, amplitude=4.0, frequency=0.3, speed=2.0)` | X-Offsets pro Zeile. |
| `mode7_earthquake(n_rows, time, amplitude=2.0, decay=True)` | X/Y-Offsets für Erschütterung. |
| `mode7_tunnel(n_rows, twist=0.5)` | Winkeloffsets für Tunnel. |
| `mode7_curve(n_rows, time, curvature=0.3, period=80.0)` | Winkeloffsets für Kurven. |
| `scanline_apply(x_offsets=None, wrap=False, fill_color=0)` | Bildschirmzeilen horizontal verschieben. |
| `scanline_wave(time, amplitude=4.0, frequency=0.1, speed=2.0, y_start=0, y_end=None)` | Sinuswelle. |
| `scanline_jitter(amplitude=2, seed=None, y_start=0, y_end=None)` | Zufällige Zeilenverschiebung. |
| `scanline_lens(center_y, strength=8.0, radius=40, y_start=0, y_end=None)` | Linsenverzerrung. |
| `scanline_interlace(odd_offset=1, even_offset=-1, y_start=0, y_end=None)` | Abwechselnde Zeilenverschiebung. |
| `scanline_pinch(time, amplitude=2.0, period=60.0, y_start=0, y_end=None)` | Pulsierende Verzerrung. |
| `split_layout(mode="full")` | full, horizontal, vertical, quad. |
| `viewport(idx=0)` | 0 = Gesamtbild, 1–4 = Spieleransicht. |
| `for_each_player(callback, n=None)` | Callback je aktiver Spieleransicht aufrufen. |
| `viewport_rect(idx=None)` | Rechteck (x,y,w,h) der Ansicht. |
| `num_viewports()` | Anzahl Spieleransichten. |
| `viewport_local(x, y, idx=None)` | Lokale Pixel in Weltkoordinaten umrechnen. |

## Beispiel

Datei: [examples/wiki/api_effects.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_effects.py)

```python
import py16

def draw():
    py16.cls(0)
    py16.rectfill(20, 80, 180, 90, 12)
    offsets = py16.scanline_wave(py16.t(), amplitude=4, y_start=80)
    py16.scanline_apply(offsets, wrap=False)
    py16.text("WAVE", 8, 8)

def update():
    pass  # this example has no game logic

py16.run(update, draw)
```

Mode-7-Helfer erwarten `n_rows = py16.HEIGHT - horizon_y`; Screen-Scanline-Helfer beziehen sich dagegen auf das gesamte Bild. Zeichne HUD nach dem Scanline-Effekt.

Siehe auch: [API-Referenz](DE-API) · [Tutorial: Mode 7](DE-Mode7) · [Tutorial: Partikel und Scanlines](DE-Grafikeffekte) · [Tutorial: Lokaler Multiplayer](DE-Multiplayer)

---

Quellcode: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py) · [scanlines.py](https://github.com/ProfPlanloz/py16/blob/main/py16/scanlines.py) · [splitscreen.py](https://github.com/ProfPlanloz/py16/blob/main/py16/splitscreen.py)
