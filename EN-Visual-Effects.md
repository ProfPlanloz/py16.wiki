[Deutsch](DE-Grafikeffekte) · [English](EN-Visual-Effects) · [Wiki / Home](Home)

# Tutorial: Particles and scanlines

Press Z for a particle burst. This effect combines particle physics, additive blending and horizontal scanline shifting.

File: [examples/wiki/visual_effects.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/visual_effects.py)

```python
import py16

def update():
    if py16.btnp('z'):
        py16.burst(128, 110, count=35, color=10,
                   life=45, speed=2, ay=0.07, blend="add")
    py16.particles_update()

def draw():
    py16.cls(0)
    py16.particles_draw()
    offsets = py16.scanline_wave(py16.t(), amplitude=2, y_start=70)
    py16.scanline_apply(offsets)
    py16.text("Z: SPARKS", 8, 8)

py16.run(update, draw)
```

Particles live for 45 frames (about 0.75 s at 60 FPS). `ay` adds gravity; `drag` can reduce velocity each frame. For continuous effects, create an `Emitter` and call `emitter.update()` once per frame in addition to the global particle update. Call `scanline_apply` after drawing the world and before the HUD so the HUD stays readable. `wrap=True` makes pixels reappear at the opposite edge.

[Particle API](EN-API-Particles) · [Effects API](EN-API-Effects).

---

Source code: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py) · [scanlines.py](https://github.com/ProfPlanloz/py16/blob/main/py16/scanlines.py)
