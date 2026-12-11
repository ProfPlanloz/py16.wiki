[Deutsch](DE-Studio-Export) · [English](EN-Studio-Export) · [Wiki / Home](Home)

# Studio: native export and file formats

## Generate a preview cartridge

1. In Sprite Studio create a short animation with frames ≤64×64. In **Native export** choose **Current sprite** or **Open sheet**, assign a name and optionally load matching collision JSON.
2. Use **Current map / Open map** to add a map to layer 0–3 or **Use layer project** for all four layers. Animations are retained. Graphics are snapshots: re-import after editing.
3. Check atlas occupancy. 1024 base tiles including reserved ID 0; animations require contiguous rectangles. Exact duplicates can be shared. The greedy compiler cannot guarantee optimal packing; shorten animations, use smaller sprites or fewer unique tiles if space runs out.
4. **Save new .p16 preview cartridge** creates a new cartridge (v3) with sprite sheet, map layers, flags and preview code. It does not overwrite existing cartridges. **Save atlas as PNG** is optional.
5. Copy `.p16` to the [cartridge directory](EN-Playing), open BIOS and launch preview. Arrows scroll, Z switches animations. Test graphics and flags in the native game. Preview contains no game physics, audio or finished gameplay.

## File format overview

| Extension | Contents and notes |
| --- | --- |
| `.p16canvas` | 256×224 canvas; v2 for 00–0F, v3 for higher indices |
| `.p16sheet32x64` (example) | Animation; v1 16 colors, v2 extended index range |
| `.p16collisions.json` | Per-frame rectangles, separate from graphics |
| `.p16tileset` | Tile library with solid flags; v2 extended colors |
| `.p16tilemap` | JSON map v1; corresponding tileset and fingerprint |
| `.p16layers` | Four layers with libraries; v2 extended colors |
| `.p16objects` | Map copy and object metadata |
| `.p16track` | Track project with graphics, surfaces and points |
| `.p16` | Native preview cartridge; not a Studio project file |

## Avoid errors

- Older Studio versions may not read new color formats. For compatibility export in standard 16-color mode.
- Native compilers may reject opaque black in tiles (RGB color key). Distinguish transparent 00 and visible dark colors.
- If atlas space is insufficient, previous export data remains unchanged. Read the message and reduce assets.
- Object and track JSON belong to game logic. For multi-file projects use [PY16 Archive](EN-Archive); do not assume Studio integrates metadata into PDFs automatically.

[Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md) · [Native export source](https://github.com/ProfPlanloz/py16_studio/blob/main/py16studio/native_export.py)

See also: [Studio project formats](EN-Studio-Formats)
