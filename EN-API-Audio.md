[Deutsch](DE-API-Audio) · [English](EN-API-Audio) · [Wiki / Home](Home)

# API: Sound and samples

Eight sound channels, 64 SFX patches, 64 music patterns and eight tracks. Samples occupy 16 slots of up to 256 KB each.

| `py16` API | Description |
| --- | --- |
| `tone(pitch, duration_ms=100, wave=WAVE_SQUARE, channel=-1, pulse_width=0.5, attack_ms=0, decay_ms=0, sustain=1.0, release_ms=0)` | Tone in Hz; times in ms; channel -1 automatic, 0–7 fixed. |
| `sfx(sfx_id, channel=-1)` | Play SFX patch. |
| `music(track_id, fade_ms=0)` | Start music track; -1 stops. |
| `load_sample(slot, path, base_note=None, name=None)` | Import WAV/OGG into sample slot. |
| `play_sample(slot, note=None, channel=-1, volume=1.0)` | Play sample; None = base note. |
| `clear_sample(slot)` | Clear sample slot. |
| `set_sample_name(slot, name)` | Name a sample. |
| `set_sample_base_note(slot, note)` | Set base note as PY16 note index. |

## Example

File: [examples/wiki/api_audio.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_audio.py)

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

Waveforms: `WAVE_SQUARE`, `WAVE_TRIANGLE`, `WAVE_SAW`, `WAVE_NOISE`. Tracker instruments 8–23 correspond to sample slots 0–15. PWM affects square waves only; sustain is a level from 0 to 1.

---

Source code: [audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/audio.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py)

**Implementation note:** `sfx()` with `channel=-1` defaults to channel 4. `music()` currently ignores `fade_ms`. See [sound design](EN-Sound-Design).
