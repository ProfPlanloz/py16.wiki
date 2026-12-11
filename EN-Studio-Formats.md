[Deutsch](DE-Studio-Formate) · [English](EN-Studio-Formats) · [Wiki / Home](Home)

# Studio project formats

This reference follows the [Studio 1.9 documentation](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md). Production files are processed before native export; they are not directly playable.

| Format | Structure and dependencies |
| --- | --- |
| P16CANVAS | v2 00–0F; v3 for higher indices; 256×224, two hex characters per pixel |
| P16SHEET | v1 16 colors; v2 extended index range; cell dimensions in header, `frames`, `columns`, `fps`, `pivot` metadata line |
| P16COLLISIONS v1 | JSON, cell dimensions, frame count, `boxes`; collision/hurtbox/hitbox rectangles in local pixels per frame |
| P16TILESET | v1/v2, tile size in header, count, transparency, optional `colors=N`; solid flag and hex pixels per tile |
| P16TILEMAP v1 | JSON cell dimensions, `tile_size`, `tileset`, `fingerprint`, `rows`; -1 = empty |
| P16LAYERS | JSON v1/v2, four slots with their own tile libraries; 8×8 base cells |
| P16OBJECTS | Object project with embedded map copy; P16OBJECTS_DATA v1 export with IDs, types, world-pixel rectangles, `properties` |
| P16TRACK | Track project; P16TRACK_DATA v1 export with `surface_rows`, `points`, `ground_layer`, `heading_convention` |

Keep paired tilemaps and tilesets together. Fingerprints help prevent mismatched graphics. Resave both after editing graphics. Object and track metadata is interpreted by game code, not automatically by the engine. The native atlas limit remains 1024 base tiles including reserved ID 0. When changing versions, open a copy and export again first.

[Studio export](EN-Studio-Export) · [Objects and tracks](EN-Studio-Objects-Tracks) · [Other asset formats](EN-Asset-Formats).
