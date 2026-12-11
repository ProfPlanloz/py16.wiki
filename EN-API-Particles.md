[Deutsch](DE-API-Partikel) · [English](EN-API-Particles) · [Wiki / Home](Home)

# API: Particles

Particles live for a set number of frames. Call `particles_update()` once per frame and `particles_draw()` when rendering.

| `py16` API | Description |
| --- | --- |
| `particle(x, y, vx=0, vy=0, life=60, color=7, size=1, ax=0.0, ay=0.0, drag=1.0, blend="normal")` | Single particle; velocity in pixels/frame. |
| `burst(x, y, count=20, color=8, life=30, speed=2.0, size=1, spread_angle=2*math.pi, base_angle=0.0, ax=0.0, ay=0.0, drag=1.0, blend="normal", speed_var=0.5, life_var=0.5)` | Particle burst; angles in radians. |
| `particles_update()` | Advance lifetime and physics. |
| `particles_draw()` | Render live particles. |
| `particles_clear()` | Remove all particles. |
| `particles_count()` | Count live particles. |
| `Emitter(x=0, y=0, rate=1, life=60, life_var=0.2, vx=0.0, vy=0.0, vx_var=0.0, vy_var=0.0, ax=0.0, ay=0.0, drag=1.0, color=7, color_list=None, size=1, blend="normal")` | Continuous source, update() each frame; emit=False pauses. |
| `burst_explosion(x, y, color=8)` | Radial particle effect. |
| `burst_sparks(x, y, color=10, direction=0)` | Sparks. |
| `burst_smoke(x, y, color=5, count=8)` | Smoke puff. |
| `burst_confetti(x, y, count=30)` | Confetti. |

## Example

File: [examples/wiki/api_particles.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_particles.py)

```python
import py16

def update():
    if py16.btnp('z'):
        py16.burst_confetti(128, 90)
    py16.particles_update()

def draw():
    py16.cls(0)
    py16.particles_draw()
    py16.text("Z: CONFETTI", 8, 8)

py16.run(update, draw)
```

`MAX_PARTICLES` bounds the system. Update emitters and particle physics separately; do not update twice per frame.

See also: [API reference](EN-API) · [Tutorial: Particles and scanlines](EN-Visual-Effects) · [Advanced particle systems](EN-Advanced-Particles)

---

Source code: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py)
