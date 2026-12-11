[Deutsch](DE-KI) · [English](EN-AI) · [Wiki / Home](Home)

# Gegner-KI und Wegfindung

Auf einem gleichmäßig gewichteten Raster findet Breitensuche (BFS) einen kürzesten Weg. Sie untersucht erreichbare Nachbarn in vier Richtungen. Eine `parent`-Tabelle rekonstruiert den Weg. Nicht erreichbare Ziele ergeben eine leere Liste.

Das Beispiel zeigt eine kleine Karte mit einer Wand und einem Durchgang. Pfeiltasten bewegen die Spielfigur um eine Zelle, der Gegner folgt alle 20 Updates. Gelbe Punkte zeigen seinen geplanten Weg; Z startet neu. Die Suche ist absichtlich auf 16×12 Zellen beschränkt.

## KI-Zustände

```mermaid
stateDiagram-v2
  [*] --> Patrol
  Patrol --> Chase: Spieler sichtbar
  Chase --> Attack: Ziel in Reichweite
  Attack --> Chase: Ziel entfernt
  Chase --> Patrol: Ziel verloren
```

Diese Zustände sind ein Entwurfsmuster, nicht Bestandteil des Beispielcodes. Für echte Spiele: Sichtweite, Angriffscooldown und Weg-Neuberechnung getrennt behandeln. Bei 128×128 Karten nicht für jeden Gegner jeden Frame suchen. Cache bei unverändertem Ziel und unveränderten Wänden; für unterschiedlich teure Felder Dijkstra oder A* verwenden.

Map-Kollisionen können über `mget()` und `fget(id, 0)` in eine Blockliste überführt werden. Flag 0 ist eine vereinbarte Bedeutung, keine automatische Physik.

Test: Stelle den Gegner hinter die Wand, prüfe den Durchgang, blockiere ihn testweise vollständig und kontrolliere das leere Ergebnis.

## Vollständiges Beispiel

Datei: [examples/wiki/pathfinding.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/pathfinding.py)

```python
from collections import deque
import py16

W, H = 16, 12
walls = {(7, y) for y in range(H) if y != 5}
player, enemy = (13, 9), (2, 2)
ticks = 0


def find_path(start, goal, blocked, width, height):
    if start in blocked or goal in blocked:
        return []
    if not all(0 <= x < width and 0 <= y < height for x, y in (start, goal)):
        return []
    queue = deque([start])
    parent = {start: None}
    while queue:
        cell = queue.popleft()
        if cell == goal:
            path = []
            while cell is not None:
                path.append(cell)
                cell = parent[cell]
            return path[::-1]
        x, y = cell
        for nxt in ((x+1,y), (x-1,y), (x,y+1), (x,y-1)):
            nx, ny = nxt
            if 0 <= nx < width and 0 <= ny < height and nxt not in blocked and nxt not in parent:
                parent[nxt] = cell
                queue.append(nxt)
    return []


def update():
    global player, enemy, ticks
    if py16.btnp('z'):
        player, enemy, ticks = (13,9), (2,2), 0
        return
    if player == enemy:
        return
    for key, dx, dy in [('left',-1,0), ('right',1,0), ('up',0,-1), ('down',0,1)]:
        if py16.btnp(key):
            nx, ny = player[0]+dx, player[1]+dy
            if 0 <= nx < W and 0 <= ny < H and (nx,ny) not in walls:
                player = (nx,ny)
            break
    ticks += 1
    if ticks % 20 == 0:
        path = find_path(enemy, player, walls, W, H)
        if len(path) > 1:
            enemy = path[1]


def draw():
    py16.cls(0)
    for x, y in walls:
        py16.rectfill(8+x*12, 24+y*12, 12, 12, 5)
    for x, y in find_path(enemy, player, walls, W, H):
        py16.rectfill(12+x*12, 28+y*12, 4, 4, 10)
    for (x,y), color in [(player,11), (enemy,8)]:
        py16.rectfill(9+x*12, 25+y*12, 10, 10, color)
    py16.text('ARROWS: MOVE  Z: RESET', 8, 8)
    if player == enemy:
        py16.text('CAUGHT! Z: RESET', 8, 180)


if __name__ == '__main__':
    py16.run(update, draw)
```

Siehe auch: [Spiele mit künstlicher Intelligenz: Minimax](DE-Minimax-KI) · [Prozedurale Welten und Kartengenerierung](DE-Prozedurale-Welten) · [Fortgeschrittene Entwicklung](DE-Entwicklung)

---

Quellcode: [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
