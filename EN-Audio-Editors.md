[Deutsch](DE-Audio-Editoren) · [English](EN-Audio-Editors) · [Wiki / Home](Home)

# Sound, music and sample editors

## F3 – SFX

A patch consists of 32 note cells. Each cell has a note, instrument, volume and effect. Select cells with mouse or arrow keys; change values with +/−. Piano keys Z-X-C… (octave 3) and Q-W-E… (octave 4) audition and write notes. Space plays the patch.

Press E for envelope editing. Up/down selects ATK, DEC, SUS, REL or PW; left/right changes the value. ATK is attack time, DEC decay to sustain, SUS sustain level, REL release, and PW square-wave pulse width.

## F4 – Music

A pattern combines four SFX channels. A track sequences up to 16 pattern slots. Tab changes focus; A/S selects the track; comma/period selects the pattern. Space plays the track, Enter the pattern only.

## F10 – Samples

Import short WAV/OGG clips into one of 16 slots (maximum 256 KB per slot). Set the base note to suit the sample. In the SFX tracker, instrument 8 uses slot 0, instrument 9 slot 1, up to instrument 23. F5 saves samples with the cartridge.

## Exercise

Create a short SFX patch, then play it in your game using `py16.sfx(0)`. Start music once at initialization with `py16.music(0)`; do not restart every frame. `py16.music(-1)` stops the track.

[Audio API](EN-API-Audio)

---

Source code: [editors_audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors_audio.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py)
