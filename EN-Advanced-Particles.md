[Deutsch](DE-Partikel-Fortgeschritten) · [English](EN-Advanced-Particles) · [Wiki / Home](Home)

# Advanced particle systems

The native PY16 particle API has a global pool with `MAX_PARTICLES = 2000` in the inspected implementation. An `Emitter` creates particles, with `rate` measured in particles per frame (fractional values are allowed). `emit=False` pauses new emissions without removing existing particles.

| Property | Unit / behavior |
| --- | --- |
| `life` | Frames |
| `vx`, `vy` | Pixels per frame |
| `ax`, `ay` | Acceleration per frame |
| `drag` | Velocity multiplier per frame |
| `blend` | normal, add, sub, alpha |

An emitter with rate 4 and lifetime 50 has about 200 live particles at equilibrium (without lifetime variation; the default `life_var` varies it). Leave headroom for other emitters. Update all emitters and then the global pool once per frame, render it after the world and before the HUD. `particles_count()` is useful for diagnostics; `particles_clear()` removes current particles.

```mermaid
flowchart LR
  A[Emitter.update] --> B[particles_update]
  B --> C[Draw world]
  C --> D[particles_draw]
  D --> E[HUD]
```

The [weather lab](EN-Weather-Effects) demonstrates the technique without external graphics. See also [particle API](EN-API-Particles). Source: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py).
