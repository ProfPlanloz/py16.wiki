[Deutsch](DE-Pixel-Werkzeug) · [English](EN-Pixel-Tool) · [Wiki / Home](Home)

# Ein eigenes Pixel-Grafikwerkzeug entwickeln

Dieses Lernprojekt erweitert die [PY16OS-Plugin-Grundlagen](DE-PY16OS-Plugins) um einen 8×8-Editor mit 16 Farben. Es ist von den Werkzeugkonzepten in [B-IMG](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) und [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py) inspiriert, aber eine unabhängige Vorlage.

## Bedienung

| Aktion | Ergebnis |
| --- | --- |
| Farbpalette unten anklicken | Farbe 0–15 wählen |
| Linksklick oder Ziehen im Raster | Pixel setzen |
| Rechtsklick im Raster | Pipette |
| UNDO | Letzte Bearbeitung zurücknehmen |
| CLEAR → YES / NO | Löschen bestätigen / abbrechen |

Die 64 Farbwerte stehen in einer flachen Liste. Ein lokaler Rasterpunkt `(x,y)` wird zu `i = y * 8 + x`. Der Darstellungsmaßstab beträgt 8 Bildschirmpixel pro Grafikpixel. Der Undo-Verlauf speichert höchstens 16 Kopien des Rasters; eine zusammenhängende gehaltene Maustaste zählt als ein Schritt. Schnelles Ziehen kann Pixel überspringen, da keine Linieninterpolation erfolgt.

## Erweiterungsaufgaben

- Bresenham-Linien zwischen dem letzten und aktuellen Rasterpunkt zeichnen.
- Einen Flood Fill mit vier Nachbarn und einer Warteschlange ergänzen; bei identischer Zielfarbe sofort abbrechen.
- Speichern als eigenes versioniertes Format. Für Austausch mit vorhandenen Apps zuerst die [Asset-Formate](DE-Asset-Formate) beachten; das Raster ist noch kein P16IMG-Exporter.

Das Beispiel ist ein Plugin, keine direkt ausführbare Cartridge. Installiere es wie jede [PY16OS-App](DE-PY16OS-App). Die Logiktests prüfen unabhängige Fenster, Undo und Bestätigung.

## Vollständiges Beispiel: `wiki_pixel_app.py`

Datei: [examples/wiki/wiki_pixel_app.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/wiki_pixel_app.py)

```python
"""PY16OS plugin example; the OS loader is not required for logic tests."""
APP = {"id": "wiki_pixel", "name": "PIXEL LAB", "w": 116,
       "h": 112, "resizable": False}
GRID = (8, 24, 64, 64)
UNDO = (76, 24, 36, 12)
CLEAR = (76, 40, 36, 12)
YES = (12, 72, 40, 12)
NO = (60, 72, 40, 12)


def inside(rect, x, y):
    rx, ry, w, h = rect
    return rx <= x < rx + w and ry <= y < ry + h


def init(win):
    win.update(pixels=[0] * 64, color=8, history=[],
               stroke=False, confirm=False)


def remember(win):
    win["history"].append(win["pixels"].copy())
    del win["history"][:-16]


def update(win, lx, ly, mp, msp, mh):
    if not mh:
        win["stroke"] = False
    if win["confirm"]:
        if mp and inside(YES, lx, ly):
            remember(win)
            win["pixels"] = [0] * 64
            win["confirm"] = False
        elif msp or (mp and inside(NO, lx, ly)):
            win["confirm"] = False
        return
    if mp and inside(UNDO, lx, ly):
        if win["history"]:
            win["pixels"] = win["history"].pop()
    elif mp and inside(CLEAR, lx, ly):
        win["confirm"] = True
        win["stroke"] = False
    elif mp and 8 <= lx < 104 and 94 <= ly < 106:
        win["color"] = (lx - 8) // 6
    elif inside(GRID, lx, ly):
        i = ((ly - 24) // 8) * 8 + (lx - 8) // 8
        if msp:
            win["color"] = win["pixels"][i]
        elif mp or mh:
            if not win["stroke"]:
                remember(win)
                win["stroke"] = True
            win["pixels"][i] = win["color"]


def draw(win, wx, wy, ww, wh, active):
    import py16
    def box(rect, color):
        x, y, w, h = rect
        py16.rectfill(wx+x, wy+y, w, h, color)
    def label(s, x, y, color=7):
        py16.text(s, wx+x, wy+y, color)
    py16.clip(wx, wy+14, ww, wh-14)
    try:
        box((0, 14, ww, wh-14), 5)
        for i, c in enumerate(win["pixels"]):
            box((8+i%8*8, 24+i//8*8, 7, 7), c)
        box(UNDO, 1); label("UNDO", 80, 27)
        box(CLEAR, 1); label("CLEAR", 80, 43)
        for c in range(16):
            box((8+c*6, 94, 6, 12), c)
        py16.rect(wx+8+win["color"]*6, wy+94, 6, 12, 7)
        if win["confirm"]:
            box((8, 52, 100, 36), 1)
            label("CLEAR IMAGE?", 12, 57)
            box(YES, 8); label("YES", 16, 75)
            box(NO, 11); label("NO", 64, 75, 0)
    finally:
        py16.clip()
```

---

[Entwicklerwerkstatt](DE-Werkstatt)
