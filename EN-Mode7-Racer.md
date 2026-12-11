[Deutsch](DE-Mode7-Rennen) · [English](EN-Mode7-Racer) · [Wiki / Home](Home)

# Tutorial: Mode 7 time trial

Drive around a rectangular circuit generated as a tilemap. Up accelerates, down brakes, left/right steers. Z resets the car. Pass four checkpoints in order to count a lap. The example renders a perspective ground plane; it is not a 3D physics simulation. NumPy is recommended.

## Driving model

Position uses world pixels, angles use radians (0 = right). Cosine and sine determine forward motion. Grass slows the car more than the road; coordinates are bounded. Checkpoints are circles in the world, not an engine feature.


## Complete code

Save the code as `mode7_racer.py`, or download the finished file via the link directly above the code. Run `python mode7_racer.py`.

**Known bug (py-16 1.2):** With NumPy installed (e.g. via `py-16[all]`), `py16.mode7()` can stop with `IndexError: index 128 is out of bounds`. This example hits it in the first frame. Cause and workaround: [Debugging](EN-Debugging#known-source-bugs).

File: [examples/wiki/mode7_racer.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/mode7_racer.py)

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

## Extensions

Replace the map with a Studio track, use `surface_rows` for grip and read start points from `track.json`. Add best lap times and visible checkpoint graphics. [Studio tracks](EN-Studio-Objects-Tracks) · [Mode 7](EN-Mode7).
