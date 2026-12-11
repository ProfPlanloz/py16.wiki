[Deutsch](DE-Spielphysik) · [English](EN-Game-Physics) · [Wiki / Home](Home)

# Advanced game physics

Native PY16 calls game callbacks with a target of 60 FPS. This example uses one fixed logical step per `update`; if FPS drops, gameplay slows. Units are pixels and pixels per frame, not meters and seconds.

## Integration and collision

Add gravity to `vy` and clamp both velocity components to ±32. Then update the position in substeps whose count depends on the largest velocity component and radius. When crossing a boundary, clamp the position to the valid region and multiply that velocity component by a negative restitution factor.

| Value | Meaning |
| --- | --- |
| `R=5` | Ball radius |
| `0.25` | Gravity per frame |
| `0.8 / 0.75` | Side / floor and ceiling restitution |
| `n` | Substeps per frame |

This is a simple arcade ball, not a general physics engine. Substeps reduce tunneling but do not replace continuous collision detection. Clamping to the rectangular outer walls prevents ending outside. Thin obstacles, moving bodies and diagonal tile collisions require additional tests. Ground contact is simplified; minor resting jitter is possible.

Left/right accelerate horizontally; up jumps near the floor, Z resets. Run `python physics_lab.py`. 2000 simulated steps and a side-wall rebound were checked. See [platformer](EN-Platformer) for tile collisions.

## Complete example: `physics_lab.py`

File: [examples/wiki/physics_lab.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/physics_lab.py)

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

[Developer workshop](EN-Workshop)
