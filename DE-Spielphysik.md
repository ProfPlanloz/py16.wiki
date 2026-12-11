[Deutsch](DE-Spielphysik) · [English](EN-Game-Physics) · [Wiki / Home](Home)

# Fortgeschrittene Spielphysik

Die native PY16 ruft die Spiel-Callbacks mit einem Ziel von 60 FPS auf. Das Beispiel arbeitet mit einem festen logischen Schritt pro `update`; bei zu niedriger Bildrate läuft das Spiel langsamer. Die Einheiten sind Pixel und Pixel pro Frame, nicht Meter und Sekunden.

## Integration und Kollision

Wir addieren Schwerkraft auf `vy` und begrenzen beide Geschwindigkeiten auf ±32. Die Position wird dann in Teilbewegungen aktualisiert, deren Anzahl von der größten Geschwindigkeitskomponente und dem Radius abhängt. Bei einer Grenzüberschreitung wird die Position in den gültigen Bereich zurückgesetzt und die jeweilige Geschwindigkeitskomponente mit negativem Rückprallfaktor multipliziert.

| Wert | Bedeutung |
| --- | --- |
| `R=5` | Ballradius |
| `0.25` | Schwerkraft pro Frame |
| `0.8 / 0.75` | Rückprallfaktoren an Seiten / Boden und Decke |
| `n` | Teilbewegungen pro Frame |

Das Beispiel ist ein einfacher Arcade-Ball, keine allgemeine Physik-Engine. Teilbewegungen reduzieren Sprünge über Hindernisse; sie ersetzen keine kontinuierliche Kollisionserkennung. Das Abklemmen an den rechteckigen Außenwänden verhindert, dass der Ball außerhalb endet. Für dünne Wände, bewegte Objekte und diagonale Tile-Kollisionen sind zusätzliche Tests erforderlich. Bodenkontakt wird vereinfacht; leichter Restjitter ist möglich.

Pfeiltasten links/rechts beschleunigen horizontal; oben springt in Bodennähe, Z setzt zurück. `python physics_lab.py` startet das Beispiel. 2000 simulierte Schritte sowie ein Seitenwand-Rückprall wurden geprüft. Siehe [Jump-and-Run](DE-Jump-and-Run) für Tile-Kollisionen.

## Vollständiges Beispiel: `physics_lab.py`

Datei: [examples/wiki/physics_lab.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/physics_lab.py)

```python
"""Fixed-step circle with wall bounce and bounded substeps."""
from math import ceil
R, W, H = 5, 256, 200


def step(x, y, vx, vy):
    vx = max(-32, min(32, vx))
    vy = max(-32, min(32, vy + 0.25))
    n = max(1, ceil(max(abs(vx), abs(vy)) / R))
    for _ in range(n):
        x += vx/n
        y += vy/n
        if x < R or x > W-R:
            x = max(R, min(W-R, x))
            vx *= -0.8
        if y < R or y > H-R:
            floor = y > H-R
            y = max(R, min(H-R, y))
            vy *= -0.75
            if floor and abs(vy) < 0.5:
                vy = 0
    return x, y, vx, vy


ball = (128., 30., 2., 0.)


def init():
    global ball
    ball = (128., 30., 2., 0.)


def update():
    import py16
    global ball
    if py16.btnp('z'):
        init()
        return
    x, y, vx, vy = ball
    vx += 0.2 * (int(py16.btn('right')) - int(py16.btn('left')))
    if py16.btnp('up') and y >= H-R-1:
        vy = -6
    ball = step(x, y, vx, vy)


def draw():
    import py16
    x, y, vx, vy = ball
    py16.cls(0)
    py16.line(0, H, 255, H, 7)
    py16.circfill(int(x), int(y), R, 10)
    py16.text('ARROWS: MOVE / JUMP  Z: RESET', 4, 210, 7)


if __name__ == '__main__':
    import py16
    py16.run(update, draw, init)
```

---

[Entwicklerwerkstatt](DE-Werkstatt)
