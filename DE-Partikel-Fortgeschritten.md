[Deutsch](DE-Partikel-Fortgeschritten) · [English](EN-Advanced-Particles) · [Wiki / Home](Home)

# Fortgeschrittenes Partikelsystem

Die native PY16-Partikel-API besitzt einen globalen Pool mit `MAX_PARTICLES = 2000` in der geprüften Implementierung. Eine `Emitter`-Instanz erzeugt Partikel, `rate` gibt Partikel pro Frame an (auch Bruchteile). `emit=False` unterbricht neue Emissionen, vorhandene Partikel leben weiter.

| Eigenschaft | Einheit / Verhalten |
| --- | --- |
| `life` | Frames |
| `vx`, `vy` | Pixel pro Frame |
| `ax`, `ay` | Beschleunigung pro Frame |
| `drag` | Geschwindigkeitsfaktor pro Frame |
| `blend` | normal, add, sub, alpha |

Ein Emitter mit Rate 4 und Lebensdauer 50 erzeugt im Gleichgewicht ungefähr 200 gleichzeitig lebende Partikel (ohne Lebensdauervariation; der Standardwert `life_var` variiert die Dauer). Plane Reserven für weitere Emitter. Aktualisiere alle Emitter und danach den globalen Pool genau einmal pro Frame, zeichne ihn nach der Welt und vor dem HUD. `particles_count()` dient zur Diagnose; `particles_clear()` entfernt vorhandene Partikel.

```mermaid
flowchart LR
  A[Emitter.update] --> B[particles_update]
  B --> C[Welt zeichnen]
  C --> D[particles_draw]
  D --> E[HUD]
```

Das [Wetterlabor](DE-Wettereffekte) zeigt die Technik ohne externe Grafiken. Weitere Beispiele: [Partikel-API](DE-API-Partikel). Quelle: [particles.py](https://github.com/ProfPlanloz/py16/blob/main/py16/particles.py).
