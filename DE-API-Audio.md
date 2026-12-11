[Deutsch](DE-API-Audio) · [English](EN-API-Audio) · [Wiki / Home](Home)

# API: Sound und Samples

Acht Soundkanäle, 64 SFX-Patches, 64 Musikpatterns und acht Tracks. Samples belegen 16 Slots mit maximal 256 KB pro Slot.

| `py16` API | Beschreibung |
| --- | --- |
| `tone(pitch, duration_ms=100, wave=WAVE_SQUARE, channel=-1, pulse_width=0.5, attack_ms=0, decay_ms=0, sustain=1.0, release_ms=0)` | Ton in Hz; Zeiten in ms; Kanal -1 automatisch, 0–7 fest. |
| `sfx(sfx_id, channel=-1)` | SFX-Patch abspielen. |
| `music(track_id, fade_ms=0)` | Musiktrack starten; -1 stoppt. |
| `load_sample(slot, path, base_note=None, name=None)` | WAV/OGG in Sample-Slot importieren. |
| `play_sample(slot, note=None, channel=-1, volume=1.0)` | Sample abspielen; None = Grundton. |
| `clear_sample(slot)` | Sample-Slot leeren. |
| `set_sample_name(slot, name)` | Sample benennen. |
| `set_sample_base_note(slot, note)` | Grundton als PY16-Notenindex setzen. |

## Beispiel

Datei: [examples/wiki/api_audio.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_audio.py)

```python
import py16

def update():
    if py16.btnp('z'):
        py16.tone(440, 180, py16.WAVE_SQUARE,
                  pulse_width=0.25, attack_ms=15,
                  decay_ms=30, sustain=0.6, release_ms=50)

def draw():
    py16.cls(0)
    py16.text("Z: SOUND", 8, 8)

py16.run(update, draw)
```

Wellenformen: `WAVE_SQUARE`, `WAVE_TRIANGLE`, `WAVE_SAW`, `WAVE_NOISE`. Instrumente 8–23 im Tracker entsprechen Sample-Slots 0–15. PWM beeinflusst nur Rechteckwellen; Sustain ist ein Pegel von 0 bis 1.

---

Quellcode: [audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/audio.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py)

**Implementierungshinweis:** `sfx()` nutzt bei `channel=-1` standardmäßig Kanal 4. `music()` wertet `fade_ms` derzeit nicht aus. Siehe [Sounddesign](DE-Sounddesign).
