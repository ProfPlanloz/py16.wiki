[Deutsch](DE-API-Partikel) · [English](EN-API-Particles) · [Wiki / Home](Home)

# API: Partikel

Partikel leben eine definierte Zahl von Frames. Rufe `particles_update()` einmal pro Frame und `particles_draw()` beim Zeichnen auf.

| `py16` API | Beschreibung |
| --- | --- |
| `particle(x, y, vx=0, vy=0, life=60, color=7, size=1, ax=0.0, ay=0.0, drag=1.0, blend="normal")` | Einzelpartikel; Geschwindigkeit in Pixel/Frame. |
| `burst(x, y, count=20, color=8, life=30, speed=2.0, size=1, spread_angle=2*math.pi, base_angle=0.0, ax=0.0, ay=0.0, drag=1.0, blend="normal", speed_var=0.5, life_var=0.5)` | Partikelwolke, Winkel in Radiant. |
| `particles_update()` | Lebensdauer und Physik fortschreiben. |
| `particles_draw()` | Lebende Partikel zeichnen. |
| `particles_clear()` | Alle Partikel entfernen. |
| `particles_count()` | Lebende Partikel zählen. |
| `Emitter(x=0, y=0, rate=1, life=60, life_var=0.2, vx=0.0, vy=0.0, vx_var=0.0, vy_var=0.0, ax=0.0, ay=0.0, drag=1.0, color=7, color_list=None, size=1, blend="normal")` | Kontinuierliche Quelle, update() pro Frame; emit=False pausiert. |
| `burst_explosion(x, y, color=8)` | Radialer Partikeleffekt. |
| `burst_sparks(x, y, color=10, direction=0)` | Funken. |
| `burst_smoke(x, y, color=5, count=8)` | Rauchwolke. |
| `burst_confetti(x, y, count=30)` | Konfetti. |

## Beispiel

Datei: [examples/wiki/api_particles.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_particles.py)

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

`MAX_PARTICLES` begrenzt das System. Emitter und Partikelphysik getrennt aktualisieren; nicht doppelt pro Frame.

Siehe auch: [API-Referenz](DE-API) · [Tutorial: Partikel und Scanlines](DE-Grafikeffekte) · [Fortgeschrittenes Partikelsystem](DE-Partikel-Fortgeschritten)

---

Quellcode: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py)
