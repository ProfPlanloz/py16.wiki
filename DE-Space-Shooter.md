[Deutsch](DE-Space-Shooter) · [English](EN-Space-Shooter) · [Wiki / Home](Home)

# Tutorial: Space Shooter

Bewege dein Schiff mit links/rechts und schieße mit Z. Gegner erscheinen regelmäßig von oben. Ein Treffer bringt einen Punkt; entkommt ein Gegner oder kollidiert er mit dem Schiff, endet das Spiel. Enter startet neu.

## Spielzustand

Geschosse und Gegner sind Listen von `[x, y]`-Paaren. Eine Kopie der Listen erlaubt es, Treffer sicher zu entfernen. Die Schussfrequenz ist durch einen Cooldown begrenzt. Rechtecküberlappung (AABB) dient als einfache Kollision.


## Vollständiger Code

Speichere den Code als `space_shooter.py`, oder lade die fertige Datei über den Link direkt über dem Code. Starte mit `python space_shooter.py`.

Datei: [examples/wiki/space_shooter.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/space_shooter.py)

```python
import random
import py16
ship = score = frame = cooldown = 0
bullets, enemies = [], []
lost = False

def init():
    global ship, score, frame, cooldown, bullets, enemies, lost
    ship, score, frame, cooldown = 124, 0, 0, 0
    bullets, enemies, lost = [], [], False

def overlap(a, b, aw, ah, bw, bh):
    return a[0] < b[0]+bw and a[0]+aw > b[0] and a[1] < b[1]+bh and a[1]+ah > b[1]

def update():
    global ship, score, frame, cooldown, lost
    if lost:
        if py16.btnp('enter'):
            init()
        return
    frame += 1
    ship = max(0, min(248, ship+2*(py16.btn('right')-py16.btn('left'))))
    cooldown = max(0, cooldown-1)
    if py16.btn('z') and cooldown == 0:
        bullets.append([ship+3, 202])
        cooldown = 12
    if frame % 45 == 0:
        enemies.append([random.randrange(0, 249), 0])
    for b in bullets[:]:
        b[1] -= 4
        if b[1] < -4:
            bullets.remove(b)
    for e in enemies:
        e[1] += 1
    for b in bullets[:]:
        for e in enemies[:]:
            if overlap(b, e, 2, 4, 8, 8):
                bullets.remove(b)
                enemies.remove(e)
                score += 1
                break
    for e in enemies:
        if e[1] >= 224 or overlap([ship, 208], e, 8, 8, 8, 8):
            lost = True

def draw():
    py16.cls(0)
    py16.rectfill(ship, 208, 8, 8, 11)
    for x, y in bullets:
        py16.rectfill(x, y, 2, 4, 7)
    for x, y in enemies:
        py16.rectfill(x, y, 8, 8, 8)
    py16.text('SCORE: '+str(score), 4, 4)
    if lost:
        py16.text('GAME OVER - ENTER', 92, 110)

if __name__ == '__main__':
    py16.run(update, draw, init)
```

## Nächste Schritte

Ersetze Rechtecke durch Sprites, füge Gegnerwellen und Soundeffekte hinzu. Erhöhe die Schwierigkeit über das Spawn-Intervall, aber begrenze die Anzahl der Gegner. [Sprites](DE-API-Sprites-Maps) · [Partikel](DE-API-Partikel).
