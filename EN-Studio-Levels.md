[Deutsch](DE-Studio-Level) · [English](EN-Studio-Levels) · [Wiki / Home](Home)

# Studio: tilesets, tilemaps and layers

## Tileset Studio – build a level

1. **Load demo** opens an example level. Alternatively import an image or Canvas and choose tile size 8, 16 or 32. Target width/height of 0 keeps source pixels; two positive values resize. Edges not aligned to the grid are padded.
2. Merge identical tiles if enabled. Select in the library; left mouse paints, right erases, middle mouse or Shift+left-click picks the tile under the cursor.
3. **Solid / collision** marks a tile solid; every instance inherits that property. **Show collisions** visualizes it without simulating physics.
4. **Edit tile pixels …** modifies the selected tile and all instances, not its ID or flag. Save map and tileset together after editing: the tilemap contains a graphics-bank fingerprint.
5. **Save level + tileset** creates `.p16tilemap` and `.p16tileset`. Keep them together. PNG export contains graphics only. `-1` represents an empty studio cell; native export reserves ID 0.

## Layer Studio – four layers

1. Choose **New** or **Demo**. Select active layer 0–3. **Use current tilemap**, **Open tilemap** or **Tileset as empty layer** imports into the active layer. 16×16/32×32 tiles split into native 8×8 tiles without scaling.
2. Paint, erase and pick tiles. Visibility, solo, grid and zoom are preview options. Only the active layer is edited. Undo/redo covers up to 24 steps (maps, flags, imports, resizing).
3. Maximum 128 × 128 native cells (1024 × 1024 pixels). Shrink only if no occupied cell is lost. Each layer has its own graphics library.
4. **Save project** creates `.p16layers` with all four maps and libraries; **Export layers separately** produces matching map/tileset pairs. **Composite PNG** shows visible layers without grid or collision markers.
5. In **Native export**, use **Use layer project** to import all layers. Hidden layers are also exported. Your game defines drawing order, camera, parallax and collision.

## Native limits

All layers and animations share a 256 × 256 atlas with 1024 8 × 8 IDs including reserved ID 0. A studio library can exceed console capacity. Larger tiles increase native cell count. The compiler merges identical base tiles only when their solid property matches. Flag 0 is a collision convention, not automatic physics.

[Native export](EN-Studio-Export) · [RPG example](EN-RPG) · [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
