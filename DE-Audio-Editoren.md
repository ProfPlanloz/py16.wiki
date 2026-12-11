[Deutsch](DE-Audio-Editoren) · [English](EN-Audio-Editors) · [Wiki / Home](Home)

# Sound, Musik und Sample-Editor

## F3 – SFX

Ein Patch besteht aus 32 Notenzellen. Jede Zelle enthält Note, Instrument, Lautstärke und Effekt. Wähle Zellen mit der Maus oder Pfeiltasten, ändere Werte mit +/−. Die Piano-Tasten Z-X-C… (Oktave 3) und Q-W-E… (Oktave 4) spielen und schreiben Noten. Space spielt den Patch.

Mit E wechselst du zur Hüllkurve. Hoch/Runter wählt ATK, DEC, SUS, REL oder PW; Links/Rechts ändert den Wert. ATK ist Anstiegszeit, DEC Abklingzeit bis Sustain, SUS Haltepegel, REL Ausklang, PW Pulsbreite der Rechteckwelle.

## F4 – Musik

Ein Pattern verbindet vier SFX-Spuren. Ein Track reiht bis zu 16 Pattern-Slots aneinander. Tab wechselt den Fokus; A/S wählt den Track; Komma/Punkt wählt das Pattern. Space spielt den Track, Enter nur das Pattern.

## F10 – Samples

Importiere kurze WAV-/OGG-Clips in einen der 16 Slots (maximal 256 KB pro Slot). Setze den Grundton passend zum Sample. Im SFX-Tracker nutzt Instrument 8 den Slot 0, Instrument 9 den Slot 1 usw. bis Instrument 23. F5 speichert die Samples mit der Cartridge.

## Übung

Erstelle einen kurzen SFX-Patch, dann spiele ihn mit `py16.sfx(0)` aus deinem Spiel ab. Starte Musik einmal beim Initialisieren mit `py16.music(0)`; nicht in jedem Frame neu starten. Mit `py16.music(-1)` stoppst du den Track.

[API: Audio](DE-API-Audio)

---

Quellcode: [editors_audio.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors_audio.py) · [samples.py](https://github.com/ProfPlanloz/py16/blob/main/py16/samples.py) · [tracker.py](https://github.com/ProfPlanloz/py16/blob/main/py16/tracker.py)
