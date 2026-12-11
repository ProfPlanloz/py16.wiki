[Deutsch](DE-Grafikeffekte) · [English](EN-Visual-Effects) · [Wiki / Home](Home)

# Tutorial: Partikel und Scanlines

Drücke Z für einen Partikelschub. Der Effekt kombiniert Partikelphysik, additive Mischung und horizontale Zeilenverschiebung.

Datei: [examples/wiki/visual_effects.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/visual_effects.py)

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

Die Partikel leben 45 Frames (etwa 0,75 s bei 60 FPS). `ay` erzeugt Schwerkraft; `drag` kann Geschwindigkeit pro Frame reduzieren. Für dauerhafte Effekte erstelle einen `Emitter` und rufe `emitter.update()` einmal pro Frame zusätzlich zur globalen Partikelaktualisierung auf. `scanline_apply` nach der Welt, vor dem HUD aufrufen. Das HUD bleibt so lesbar. `wrap=True` lässt Pixel an der gegenüberliegenden Bildschirmkante wieder erscheinen.

[Partikel-API](DE-API-Partikel) · [Effekt-API](DE-API-Effekte).

---

Quellcode: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py) · [scanlines.py](https://github.com/ProfPlanloz/py16/blob/main/py16/scanlines.py)
