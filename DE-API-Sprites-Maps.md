[Deutsch](DE-API-Sprites-Maps) · [English](EN-API-Sprites-Maps) · [Wiki / Home](Home)

# API: Sprites, Maps und Flags

Das Sprite-Sheet enthält 32 × 32 Sprites zu 8 × 8 Pixeln. Sprite-IDs 0–1023 werden zeilenweise vergeben. Map-Koordinaten sind Tile-Koordinaten, Bildschirmpositionen Pixel.

| `py16` API | Beschreibung |
| --- | --- |
| `sset(x, y, color_index)` | Pixel im Sprite-Sheet setzen. |
| `sget(x, y)` | Sprite-Sheet-Pixel lesen. |
| `spr(sprite_id, x, y, w=1, h=1, flip_x=False, flip_y=False)` | Sprite zeichnen; w/h in 8-Pixel-Tiles. |
| `load_spritesheet(filename)` | PNG laden und an Palette anpassen. |
| `mset(cel_x, cel_y, sprite_id, layer=0)` | Map-Tile auf Layer 0–3 setzen. |
| `mget(cel_x, cel_y, layer=0)` | Sprite-ID einer Map-Zelle abfragen. |
| `mclear(layer=0)` | Layer auf ID 0 setzen. |
| `draw_map(cel_x, cel_y, sx, sy, cel_w, cel_h, layer_flag=-1, layer=0)` | Map-Ausschnitt zeichnen; Flag -1 = alle, 0–7 = filtern. |
| `fset(sprite_id, flag_index, value=True)` | Sprite-Flag 0–7 setzen. |
| `fget(sprite_id, flag_index=None)` | Flag prüfen oder ohne Index das Flag-Byte lesen. |

## Beispiel

Datei: [examples/wiki/api_sprites_maps.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/api_sprites_maps.py)

```python
import py16

def init():
    for y in range(8):
        for x in range(8):
            py16.sset(8+x, y, 11)
    py16.fset(1, 0, True)
    for x in range(32):
        py16.mset(x, 20, 1, layer=0)

def draw():
    py16.cls(0)
    py16.draw_map(0, 0, 0, 0, 32, 28, layer=0)

def update():
    pass  # this example has no game logic

py16.run(update, draw, init)
```

`NUM_LAYERS` gibt die Anzahl der Layer an. Flags sind pro Sprite-ID gespeichert, nicht pro Map-Zelle. Eine Kollision muss die Spiellogik selbst prüfen.

---

Quellcode: [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)

**Bekannter Fehler:** Der NumPy-PNG-Import enthält im geprüften Quellcode einen falschen Variablennamen. Siehe [Debugging](DE-Debugging).
