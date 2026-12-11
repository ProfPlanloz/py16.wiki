[Deutsch](DE-Studio-Grafik) · [English](EN-Studio-Graphics) · [Wiki / Home](Home)

# Studio: Canvas, sprites and colors

This guide targets Studio 1.9. See [installation and overview](EN-Studio). Choose Deutsch or English from **Language**, save your work and restart Studio.

## Canvas Studio

1. Open an image. Conversion targets 256 × 224 pixels.
2. Adjust contrast, saturation and sharpness. Compare with dithering disabled first.
3. Choose a color budget of 16, 32, 64, 128 or 256. **Standard** uses the first N palette entries; **Optimized** selects suitable native indices from the full fixed palette.
4. Save `.p16canvas` and optionally export PNG at 1–4× scale. The file contains indices, not a new RGB palette. Batch conversion is available.

## Sprite Studio

1. Open a PNG, video or folder of PNG frames. Transparent PNGs need no chroma key; for green/blue screen select key and threshold.
2. Select width and height. Studio handles up to 128 pixels per axis; keep native animation frames at most 64 × 64. For video set sampling FPS (not above source FPS), time range and optional crop. PNG sequence FPS controls playback speed.
3. Tracking: `none` preserves position, `x` centers horizontally, `xy` also fixes the bottom edge. Prefer `x` or `none` for jumps; try `xy` for walking. Use consistent crop/cell sizes across animations. Auto-crop and fixed crop are alternatives.
4. Convert, review timeline, delete empty frames or keep the desired range. Set pivot in cell pixels (default bottom center). FPS/pivot can also be applied directly to loaded sheets.
5. Edit the selected frame in the pixel editor. **Apply** updates memory; then save the sheet. Dialog undo/redo covers 64 transactions.
6. Optionally draw collision, hurtbox and hitbox rectangles per frame and save as `.p16collisions.json`. These cell-relative rectangles are not evaluated automatically by the game; mirror them when flipping sprites. Save graphics as `.p16sheet…` or PNG.

## Colors and transparency

Studio 1.6+ supports optimized color selection and Bayer 4×4 instead of Floyd–Steinberg. Optimization uses the same native indices and does not reduce atlas memory (one byte per pixel). Index 00 is the transparent sprite color key; visible pure black can be problematic in native export. Canvas may use index 00 as black. The 256 slots are not all distinct RGB values. The cartridge does not persist a custom RGB palette.

**Colors …** shows indices and pixel counts. Check animation flicker; try Optimized with 32 or 64 colors and no dithering or Bayer. Saved graphics are not requantized when reopened.

[Native export](EN-Studio-Export) · [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
