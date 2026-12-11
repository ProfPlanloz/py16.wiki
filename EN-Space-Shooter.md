[Deutsch](DE-Space-Shooter) · [English](EN-Space-Shooter) · [Wiki / Home](Home)

# Tutorial: Space Shooter

Move the ship with left/right and fire with Z. Enemies regularly appear at the top. Each hit scores a point; an escaping enemy or a collision with the ship ends the game. Enter restarts.

## Game state

Bullets and enemies are lists of `[x, y]` pairs. Iterating over copies allows safe removal on hits. A cooldown limits the fire rate. Axis-aligned rectangle overlap (AABB) provides simple collision detection.


## Complete code

Save the code as `space_shooter.py`, or download the finished file via the link directly above the code. Run `python space_shooter.py`.

File: [examples/wiki/space_shooter.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/space_shooter.py)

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

## Next steps

Replace rectangles with sprites, add enemy waves and sound effects. Increase difficulty via the spawn interval but cap enemy counts. [Sprites](EN-API-Sprites-Maps) · [Particles](EN-API-Particles).
