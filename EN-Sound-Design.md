[Deutsch](DE-Sounddesign) · [English](EN-Sound-Design) · [Wiki / Home](Home)

# Sound design and music production

The sound engine has eight channels. The tracker uses 0–3 for music; `sfx(id)` defaults to channel 4 (not the next free channel). For simultaneous effects, explicitly choose 4–7. In contrast, `tone()` supports channel -1 for automatic selection.

## ADSR envelope

```mermaid
flowchart LR
  A[Attack: rise] --> D[Decay: fall]
  D --> S[Sustain: held level]
  S --> R[Release: tail]
```

Attack, decay and release are in milliseconds; sustain is a level from 0 to 1. PWM affects only the square wave. The sound lab below demonstrates three short tones on Z, X and A. Actual sound depends on the audio backend.

| Effect | Starting point |
| --- | --- |
| Pickup | short bright square tone |
| Impact | short decaying noise patch |
| Menu | quiet short tone |
| Background | longer triangle tones and patterns |

## Tracker workflow

1. F3: Create an SFX patch with 32 note cells; choose note, instrument, volume and effect. E opens envelope editing.
2. F4: Combine four SFX channels into patterns and arrange a track. TAB switches focus; Space plays the track, Enter the pattern.
3. F10: Import short WAV/OGG samples (16 slots, up to 256 KB each). Instruments 8–23 reference these slots.
4. Start music once at startup or a state transition, not every frame; trigger effects on events.
5. Save with F5 and reload the cartridge to check the embedded data.

`music(-1)` stops the tracker. `fade_ms` exists in the signature but is not used in the reviewed implementation. Do not rely on automatic fades. See [audio API](EN-API-Audio) and [audio editors](EN-Audio-Editors).

## Complete example

File: [examples/wiki/sound_lab.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/sound_lab.py)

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

Source: [audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/audio.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py)
