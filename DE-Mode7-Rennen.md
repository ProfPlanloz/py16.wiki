[Deutsch](DE-Mode7-Rennen) · [English](EN-Mode7-Racer) · [Wiki / Home](Home)

# Tutorial: Mode-7-Zeitrennen

Fahre auf einer rechteckigen Rundstrecke, die als Tilemap erzeugt wird. Hoch beschleunigt, runter bremst, links/rechts lenkt. Z setzt das Fahrzeug zurück. Passiere vier Checkpoints in Reihenfolge, um eine Runde zu zählen. Das Beispiel rendert einen perspektivischen Boden; es ist keine 3D-Physik-Simulation. NumPy wird empfohlen.

## Fahrmodell

Die Position liegt in Weltpixeln, Winkel in Radiant (0 = rechts). Vorwärtsbewegung ergibt sich aus Kosinus und Sinus. Gras bremst stärker als die Straße; die Grenzen werden begrenzt. Checkpoints sind Kreise in der Welt und keine Engine-Funktion.


## Vollständiger Code

Speichere den Code als `mode7_racer.py`, oder lade die fertige Datei über den Link direkt über dem Code. Starte mit `python mode7_racer.py`.

**Bekannter Fehler (py-16 1.2):** Ist NumPy installiert (z. B. über `py-16[all]`), kann `py16.mode7()` mit `IndexError: index 128 is out of bounds` abbrechen. Das betrifft dieses Beispiel schon im ersten Frame. Ursache und Abhilfe: [Debugging](DE-Debugging#bekannte-quellcodefehler).

Datei: [examples/wiki/mode7_racer.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/mode7_racer.py)

```python
import math
import py16
x = y = angle = speed = lap = next_cp = elapsed = 0
checkpoints = [(832, 192), (832, 832), (192, 832), (192, 192)]

def road(tx, ty):
    return 16 <= tx < 112 and 16 <= ty < 112 and not (32 <= tx < 96 and 32 <= ty < 96)

def init():
    global x, y, angle, speed, lap, next_cp, elapsed
    x, y, angle, speed, lap, next_cp, elapsed = 192., 192., 0., 0., 0, 0, 0
    for j in range(8):
        for i in range(8):
            py16.sset(8+i, j, 3 if (i+j)%2 else 11)
            py16.sset(16+i, j, 5 if (i+j)%2 else 6)
    for ty in range(128):
        for tx in range(128):
            py16.mset(tx, ty, 2 if road(tx, ty) else 1)

def update():
    global x, y, angle, speed, lap, next_cp, elapsed
    if py16.btnp('z'):
        init()
        return
    elapsed += 1
    if py16.btn('up'):
        speed += .08
    if py16.btn('down'):
        speed -= .15
    limit = 4 if road(int(x)//8, int(y)//8) else 1.2
    speed = max(0, min(limit, speed*.985))
    angle += .035*(py16.btn('right')-py16.btn('left'))*(speed > .1)
    x = max(8, min(1015, x+math.cos(angle)*speed))
    y = max(8, min(1015, y+math.sin(angle)*speed))
    cx, cy = checkpoints[next_cp]
    if math.hypot(x-cx, y-cy) < 48:
        next_cp = (next_cp+1)%4
        if next_cp == 0:
            lap += 1

def draw():
    py16.cls(12)
    py16.mode7(x, y, angle, horizon_y=70, sky_color=12)
    py16.rectfill(114, 191, 28, 16, 8)
    py16.rectfill(118, 187, 20, 7, 7)
    py16.text('LAP: '+str(lap)+' CP: '+str(next_cp+1), 4, 4)
    py16.text('TIME: '+str(elapsed//60)+'S', 4, 12)
    py16.text('TARGET: '+str(checkpoints[next_cp]), 4, 20)
    # Top-down overview: 1 screen pixel per 32 world pixels.
    py16.rectfill(220, 4, 32, 32, 3)
    py16.rectfill(224, 8, 24, 24, 5)
    py16.rectfill(228, 12, 16, 16, 3)
    cx, cy = checkpoints[next_cp]
    py16.pset(220+cx//32, 4+cy//32, 10)
    py16.pset(220+int(x)//32, 4+int(y)//32, 8)

if __name__ == '__main__':
    py16.run(update, draw, init)
```

## Erweiterungen

Ersetze die Karte durch einen Studio-Track, verwende `surface_rows` für Grip und lies Startpunkte aus `track.json`. Ergänze Rundenbestzeiten und sichtbare Checkpoint-Grafik. [Studio-Strecken](DE-Studio-Objekte-Strecken) · [Mode 7](DE-Mode7).
