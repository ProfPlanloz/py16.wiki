[Deutsch](DE-Wettereffekte) · [English](EN-Weather-Effects) · [Wiki / Home](Home)

# Day/night cycles and weather effects

`weather_lab.py` combines a periodic daylight value with a rain emitter. Z toggles rain. This is a synthetic game simulation, not a weather forecast.

`daylight(frame)` produces a value between 0 and 1. A cycle lasts 1200 frames (nominally 20 seconds at 60 FPS). The maximum occurs at frame 300, the minimum at 900. Visible background and ground colors switch at a threshold in this simple demo, rather than continuously. The emitter moves across the screen width and generates rain particles; when disabled, existing particles expire naturally.

For larger games keep time independent of rendering, give weather events explicit states and change colors only through defined rendering methods. Reset blending and camera before drawing UI. Measure performance on your target hardware, for example with `py16.fps()`.

Next: [Advanced particles](EN-Advanced-Particles).

## Complete Python code

File: [examples/wiki/weather_lab.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/weather_lab.py)

```python
"""Synthetic day/night cycle and rain; not a real weather service."""

import math


def daylight(frame):
    return (1 + math.sin(2 * math.pi * (frame % 1200) / 1200)) / 2


def main():
    import py16

    frame = 0
    rain = True
    emitter = None

    def init():
        nonlocal emitter
        emitter = py16.Emitter(
            x=128, y=0, rate=4, life=50, vx=-1, vy=5, vx_var=0.5, color=12, size=1
        )

    def update():
        nonlocal frame, rain
        frame += 1
        if py16.btnp('z'):
            rain = not rain
        emitter.emit = rain
        emitter.x = (frame * 47) % 256
        emitter.update()
        py16.particles_update()

    def draw():
        light = daylight(frame)
        py16.cls(12 if light > 0.5 else 1)
        py16.circfill(
            32 + int((frame % 1200) * 192 / 1200), 40, 10, 10 if light > 0.5 else 6
        )
        py16.rectfill(0, 145, 256, 79, 3 if light > 0.5 else 5)
        py16.particles_draw()
        py16.text(f'RAIN {rain}  Z: TOGGLE', 4, 4, 7)
        py16.text(f'PARTICLES {py16.particles_count()}', 4, 12, 7)

    py16.run(update, draw, init)


if __name__ == '__main__':
    main()
```
