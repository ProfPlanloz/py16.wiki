[Deutsch](DE-PY16OS-App) · [English](EN-PY16OS-App) · [Wiki / Home](Home)

# Eine eigene PY16OS-App schreiben

Diese kleine Zähler-App zeigt die Plugin-Schnittstelle von PY16OS. ADD erhöht den Zähler, RESET setzt ihn zurück. Es handelt sich um ein Plugin, nicht um eine eigenständig startbare Cartridge.

## Installieren

1. Speichere die Datei als `wiki_counter_app.py` im Ordner `apps/` im Arbeitsverzeichnis, aus dem du PY16 startest. Fehlt der Ordner, legt PY16OS ihn beim Start an, zusammen mit einer Vorlage `example.py`.
2. Starte PY16OS neu oder gib im Terminal (CMD) `RELOAD` ein. `APPS` zeigt alle geladenen Plugins.
3. Beim ersten Laden legt PY16OS das Icon automatisch auf den Desktop. Hast du es gelöscht, holst du es per Rechtsklick auf den Desktop und ADD COUNTER zurück.

Ein Fehler im Plugin bringt PY16OS nicht zum Absturz. Bei einem Fehler in `draw` zeigt das Fenster PLUGIN ERROR und den Anfang der Meldung; Fehler in `update` werden still ignoriert. Teste die Logik deshalb zusätzlich ohne OS, wie in den [Unit-Tests](DE-Cartridge-Tests).

## Code

Datei: [examples/wiki/wiki_counter_app.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/wiki_counter_app.py)

```python
APP = {"id": "wiki_counter", "name": "COUNTER", "w": 120,
       "h": 80, "resizable": False}

def init(win):
    win["count"] = 0

def update(win, lx, ly, mp, msp, mh):
    if mp and 8 <= lx < 64 and 42 <= ly < 58:
        win["count"] += 1
    if mp and 72 <= lx < 112 and 42 <= ly < 58:
        win["count"] = 0

def draw(win, wx, wy, ww, wh, active):
    import py16
    py16.clip(wx, wy + 14, ww, wh - 14)
    try:
        py16.rectfill(wx, wy + 14, ww, wh - 14, 6)
        py16.text(str(win["count"]), wx + 8, wy + 25, 1)
        py16.rectfill(wx + 8, wy + 42, 56, 16, 11)
        py16.text("ADD", wx + 12, wy + 47, 1)
        py16.rectfill(wx + 72, wy + 42, 40, 16, 8)
        py16.text("RESET", wx + 76, wy + 47, 7)
    finally:
        py16.clip()
```

## Prüfen und erweitern

- `init` legt den Zustand im `win`-Dictionary an, nicht in globalen Variablen. PY16OS ruft `init` einmal beim Laden auf und erzeugt pro Plugin genau ein Fenster.
- Lokale Hitboxen und sichtbare Rechtecke müssen übereinstimmen, auch wenn das Fenster verschoben wird.
- Zeichnen darf keine Mausklicks simulieren oder Daten speichern. Der Clip wird nach der Ausgabe zurückgesetzt.
- Für gespeicherte Einstellungen JSON mit einem eigenen Dateinamen verwenden, Eingaben validieren und vorhandene Dateien schützen. Keine unnötigen Netzwerk- oder Systemrechte verlangen.

[Plugin-Schnittstelle](DE-PY16OS-Plugins).
