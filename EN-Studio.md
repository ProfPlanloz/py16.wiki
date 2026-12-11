[Deutsch](DE-Studio) · [English](EN-Studio) · [Wiki / Home](Home)

# PY16 Studio: Getting started and export

[PY16 Studio](https://github.com/ProfPlanloz/py16_studio) is a separate desktop tool for Canvas, sprite sheets, tilesets, four native map layers, objects and Mode 7 tracks. Its v1.9 README requires Python 3.10+.

## Launch

On Debian/Ubuntu in the extracted Studio folder:

```bash
sudo apt install python3 python3-venv python3-tk
chmod +x start_linux.sh
./start_linux.sh
```

On Windows use `start_windows.bat`; on macOS use Python with Tk and a virtual environment. First-time setup requires internet. OpenCV is only required for video.

## Workflow

1. Create graphics in the Canvas/sprite tools, prepare tilesets and design tilemaps.
2. Organize up to four layers in Layer Studio. Place objects and spawn points in Object Studio; these are metadata, not generated gameplay logic.
3. Use Native export and check sprite/map budgets. Keep original projects separately.
4. For Mode 7, import a ground texture in Mode 7 Studio, paint surface types, place starts, checkpoints and waypoints. Run Native validation.
5. Save as `.p16track` or export `ground.p16tilemap`, `ground.p16tileset`, `ground.png` and `track.json`. The game handles surface data and racing logic. `track.json` is not automatically integrated into the cartridge.

Studio track-point headings use degrees clockwise from right; the engine API uses radians. Check conventions when importing. Studio is not a second renderer. [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md) · [Mode 7](EN-Mode7).

## Detailed Studio guides

- [Canvas, sprites and colors](EN-Studio-Graphics)
- [Tilesets, tilemaps and layers](EN-Studio-Levels)
- [Objects and Mode 7 tracks](EN-Studio-Objects-Tracks)
- [Native export and formats](EN-Studio-Export)
