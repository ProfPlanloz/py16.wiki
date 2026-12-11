[Deutsch](DE-Cartridge-Format) · [English](EN-Cartridge-Format) · [Wiki / Home](Home)

# Cartridge specification (.p16)

A native cartridge is a JSON object. This page describes schema 3 as written by `cart.py`, rather than an independent standard. `width` and `height` refer to the sprite sheet, not the display.

| Field | Meaning |
| --- | --- |
| `version`, `engine` | 3, `py-16` |
| `width`, `height` | 256 each |
| `sheet` | Base64 of 65,536 palette-index bytes, row-major; 87,384 Base64 characters |
| `map` | 128 rows of 128 sprite IDs (layer 0) |
| `map_layers` | Up to three extra maps (layers 1–3); `null` for empty layers |
| `flags` | 1024 bytes represented as JSON numbers, one flag byte per sprite |
| `sfx`, `patterns`, `tracks` | Sound patches, music patterns and track sequences |
| `samples` | Sample slots, embedded audio data |
| `code` | Python source text |
| `code_file` | Optional external Python path or `null` |
| `meta` | Metadata, PDF cover and manual data |

Pixel index: `y * 256 + x`. Tile ID: `tile_y * 32 + tile_x`. Maps store IDs, not pixels; ID 0 is skipped by ordinary map drawing. Flags are bit masks (0–255). No separate cartridge RGB palette is saved; duplicate RGB values can cause index identity to be lost during saving.

```mermaid
flowchart LR
    A[JSON .p16] --> B[Base64 sheet]
    A --> C[Map and flags]
    A --> D[Audio and samples]
    A --> E[Python and metadata]
```

Older carts without `map_layers` get empty extra layers; older SFX patches receive default ADSR/PWM values. The loader is not a comprehensive schema validator. Back up files before editing; `code_file` can disclose local paths. Valid JSON does not establish safety. [Inspection tool](EN-Cartridge-Inspection) · [PDF format](EN-PDF-Format).

Source: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py).
