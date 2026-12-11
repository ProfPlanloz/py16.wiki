[Deutsch](DE-Mode7-Fortgeschritten) · [English](EN-Advanced-Mode7) · [Wiki / Home](Home)

# Mode 7 – fortgeschritten

Das [Rennspiel-Tutorial](DE-Mode7-Rennen) zeigt den Grundaufbau. Mode 7 projiziert einen Map-Layer als perspektivische Bodenfläche; es simuliert weder Fahrzeuge noch Kollisionen.

## Projektionsparameter

| Parameter | Wirkung |
| --- | --- |
| `cam_x`, `cam_y` | Weltpixel der Kamera |
| `angle` | Radiant; 0 blickt in +X-Richtung |
| `horizon_y` | Bildschirmzeile des Horizonts |
| `cam_height` | Höhe über dem Boden |
| `focal_length` | Kleinere Werte = weiteres Sichtfeld |
| `layer` | Textur aus Map-Layer 0–3 |

Die Bodenabtastung wiederholt die Map außerhalb ihrer Grenzen. Begrenze Fahrzeugkoordinaten in der Spiellogik. Zeichne den HUD nach dem Bodeneffekt. Stelle vor dem Rendern die normale Kamera wieder her.

```python
import py16

def draw_ground(x, y, angle):
    py16.camera()
    py16.cls(12)
    horizon = 72
    rows = py16.HEIGHT - horizon
    offsets = py16.mode7_wave(rows, py16.t(), amplitude=1.5)
    py16.mode7(x, y, angle, horizon_y=horizon, cam_height=24,
               focal_length=56, sky_color=12, scanline_offsets_x=offsets)
    py16.text('SPEED', 8, 8)
```

`mode7_earthquake()` liefert X/Y-Offsets, `mode7_tunnel()` und `mode7_curve()` Winkel-Offsets. Die Arrays müssen zur Anzahl der Zeilen unter dem Horizont passen. Der Effekt ändert nicht die physische Fahrzeugposition.

## Streckendaten aus Studio

`track.json` enthält `surface_rows[y][x]`, Checkpoints, Waypoints und Startpunkte. Mit `int(x)//8` bzw. `int(y)//8` (für nichtnegative Weltpositionen) erhältst du Tile-Koordinaten. Prüfe Grenzen vor dem Zugriff. Lege Grip, Geschwindigkeit und Boost als eigene Regeln fest. Winkel in Studio sind Grad, `mode7()` erwartet Radiant (`math.radians`).

Für flüssige Darstellung ist NumPy empfehlenswert. Die Python-Fallback-Version ist langsamer. Siehe [Studio-Strecken](DE-Studio-Objekte-Strecken) und [Debugging](DE-Debugging).

---

Quellcode: [mode7.py](https://github.com/ProfPlanloz/py16/blob/main/py16/mode7.py)
