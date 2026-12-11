[Deutsch](DE-Sprite-Map-Editor) · [English](EN-Sprite-Map-Editor) · [Wiki / Home](Home)

# Sprite- und Map-Editor

## F1 – Sprite-Editor

1. Öffne F1 und wähle im Sheet einen Sprite aus, z. B. ID 1.
2. Wähle eine Farbe in der 16 × 16 Palette. Zeichne auf der vergrößerten 8 × 8 Fläche mit der linken Maustaste; rechts setzt den Pixel auf Index 0.
3. Mit den Pfeiltasten wechselst du den Sprite (horizontal ±1, vertikal ±32). Die Nummerntasten 0–7 schalten die acht Flags um.
4. F5 speichert den Zustand als Cartridge.

## F2 – Map-Editor

- Klicke im Tile-Picker auf einen Sprite; A/S wechseln die vier Picker-Seiten.
- Linke Maustaste platziert den Tile, rechte setzt ID 0.
- Pfeiltasten scrollen die Karte; Shift beschleunigt das Scrollen.
- Tasten 1–4 wählen Map-Layer 0–3. Zeichne zuerst den Boden, dann dekorative Elemente auf weiteren Layern.

## Übung: Kollisionswand

Zeichne Sprite 1, setze Flag 0 und platziere ihn als Wand. Im Spiel kann `py16.fget(py16.mget(x // 8, y // 8), 0)` prüfen, ob der betreffende Punkt auf einem markierten Tile liegt. Das ist eine Punktprüfung, keine vollständige Rechteck-Kollision.

Siehe [API: Sprites und Maps](DE-API-Sprites-Maps).

---

Quellcode: [editors.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
