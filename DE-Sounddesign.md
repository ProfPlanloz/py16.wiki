[Deutsch](DE-Sounddesign) · [English](EN-Sound-Design) · [Wiki / Home](Home)

# Sounddesign und Musikproduktion

Die Sound-Engine besitzt acht Kanäle. Der Tracker nutzt 0–3 für Musik; `sfx(id)` verwendet standardmäßig Kanal 4 (nicht automatisch den nächsten freien Kanal). Für mehrere Effekte können 4–7 explizit gewählt werden. `tone()` unterstützt dagegen Kanal -1 für die automatische Auswahl.

## ADSR-Hüllkurve

```mermaid
flowchart LR
  A[Attack: Anstieg] --> D[Decay: Abfall]
  D --> S[Sustain: Haltepegel]
  S --> R[Release: Ausklang]
```

Attack, Decay und Release werden in Millisekunden angegeben; Sustain ist ein Pegel von 0 bis 1. PWM verändert nur die Rechteckwelle. Das Sound-Labor unten demonstriert drei kurze Töne mit Z, X und A. Die hörbare Wirkung hängt vom Audio-Backend ab.

| Effekt | Startpunkt |
| --- | --- |
| Sammelobjekt | kurzer heller Rechteckton |
| Treffer | kurzer Noise-Patch mit Abfall |
| Menü | leiser kurzer Ton |
| Hintergrund | längere Triangle-Töne und Pattern |

## Tracker-Workflow

1. F3: SFX-Patch mit 32 Notenzellen erstellen; Noten, Instrument, Lautstärke und Effekt wählen. E öffnet die Hüllkurvenbearbeitung.
2. F4: Patterns aus vier SFX-Spuren kombinieren und als Track anordnen. TAB wechselt den Fokus; Space spielt den Track, Enter das Pattern.
3. F10: eigene kurze WAV/OGG-Samples importieren (16 Slots, je max. 256 KB). Instrumente 8–23 referenzieren diese Slots.
4. Musik beim Start oder Zustandswechsel einmal auslösen, nicht in jedem Frame; Effekte nur bei Ereignissen.
5. F5 speichern und Cartridge neu laden, um die eingebetteten Daten zu prüfen.

`music(-1)` stoppt den Tracker. `fade_ms` steht in der Signatur, wird in der geprüften Implementierung nicht ausgewertet. Plane keine automatischen Überblendungen ein. Details: [Audio-API](DE-API-Audio), [Audio-Editoren](DE-Audio-Editoren).

## Vollständiges Beispiel

Datei: [examples/wiki/sound_lab.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/sound_lab.py)

```python
import py16


def update():
    if py16.btnp('z'):
        py16.tone(660, 100, py16.WAVE_SQUARE, channel=4,
                  pulse_width=.25, decay_ms=35, sustain=.4, release_ms=20)
    if py16.btnp('x'):
        py16.tone(160, 180, py16.WAVE_NOISE, channel=5,
                  attack_ms=2, decay_ms=80, sustain=.25, release_ms=60)
    if py16.btnp('a'):
        py16.tone(330, 300, py16.WAVE_TRIANGLE, channel=6,
                  attack_ms=40, decay_ms=50, sustain=.6, release_ms=90)


def draw():
    py16.cls(1)
    py16.text('SOUND LAB', 8, 8, 7)
    py16.text('Z: PICKUP   CH 4', 8, 40, 10)
    py16.text('X: IMPACT   CH 5', 8, 60, 8)
    py16.text('A: SOFT TONE CH 6', 8, 80, 11)


if __name__ == '__main__':
    py16.run(update, draw)
```

---

Quellcode: [audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/audio.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py)
