[Deutsch](DE-Sprite-Speicher) · [English](EN-Sprite-Memory) · [Wiki / Home](Home)

# Sprite memory and atlas

The 256 × 256 sheet contains 32 × 32 base cells of 8 × 8 pixels. IDs run left to right, then continue on the next row.

| | Column 0 | Column 1 | Column 2 | ... | Column 31 |
| --- | --- | --- | --- | --- | --- |
| Row 0 | 0 | 1 | 2 | ... | 31 |
| Row 1 | 32 | 33 | 34 | ... | 63 |
| Row 2 | 64 | 65 | 66 | ... | 95 |
| Row 31 | 992 | 993 | 994 | ... | 1023 |

A 16 × 16 sprite starting at ID 34 uses IDs 34, 35, 66 and 67. `spr(34, 80, 60, 2, 2)` draws them as a contiguous rectangle. IDs 34–37 instead form a 32 × 8 row.

```python
sid = 34
sx, sy = (sid % 32)*8, (sid // 32)*8
# (16, 8) in the sprite sheet
assert (sx, sy) == (16, 8)
```

## Memory budget

| Size | Base cells per frame | Example: 8 frames |
| --- | ---: | ---: |
| 8 × 8 | 1 | 8 |
| 16 × 16 | 4 | 32 |
| 32 × 32 | 16 | 128 |
| 32 × 64 | 32 | 256 |
| 64 × 64 | 64 | 512 |

The 1024 slots are shared by characters and map graphics. Four map layers are **not four independent atlases**. `draw_map()` skips ID 0; reserve it for empty cells. Large frame rectangles must fit entirely inside the sheet or `spr()` clips them. A 64 × 64 frame requires at least eight free columns and eight free rows.

Plan atlas blocks for scenery, characters, effects and UI; leave room for future assets. [Studio native export](EN-Studio-Export) checks available space. RGB color-key transparency may affect matching RGB values; pure black sprite pixels can become transparent.

---

Source: [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
