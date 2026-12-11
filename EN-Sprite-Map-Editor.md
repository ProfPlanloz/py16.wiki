[Deutsch](DE-Sprite-Map-Editor) · [English](EN-Sprite-Map-Editor) · [Wiki / Home](Home)

# Sprite and map editors

## F1 – Sprite editor

1. Open F1 and select a sprite in the sheet, for example ID 1.
2. Choose a color in the 16 × 16 palette. Draw on the enlarged 8 × 8 canvas with the left mouse button; right click sets a pixel to index 0.
3. Arrow keys select sprites (horizontal ±1, vertical ±32). Number keys 0–7 toggle the eight flags.
4. F5 saves the current state as a cartridge.

## F2 – Map editor

- Click a sprite in the tile picker; A/S cycle its four pages.
- Left mouse button places tiles; right sets ID 0.
- Arrow keys scroll the map; Shift speeds up scrolling.
- Keys 1–4 select map layers 0–3. Paint the ground first, then decorate on other layers.

## Exercise: collision wall

Draw sprite 1, set flag 0 and place it as a wall. In game code `py16.fget(py16.mget(x // 8, y // 8), 0)` can check whether the point is on a marked tile. This is a point test, not full rectangle collision.

See [sprite and map API](EN-API-Sprites-Maps).

---

Source code: [editors.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
