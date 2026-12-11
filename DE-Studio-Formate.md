[Deutsch](DE-Studio-Formate) · [English](EN-Studio-Formats) · [Wiki / Home](Home)

# Studio-Projektformate

Die folgende Referenz orientiert sich an der [Studio-Dokumentation 1.9](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md). Produktionsdateien werden vor dem nativen Export verarbeitet; sie sind nicht direkt spielbar.

| Format | Struktur und Kopplung |
| --- | --- |
| P16CANVAS | v2 00–0F; v3 bei höheren Indizes; 256×224, zwei Hex-Zeichen pro Pixel |
| P16SHEET | v1 16 Farben; v2 erweiterter Indexbereich; Header mit Zellgröße, Metadatenzeile `frames`, `columns`, `fps`, `pivot` |
| P16COLLISIONS v1 | JSON, Zellmaße, Framezahl, `boxes`; pro Frame Rechtecke für collision/hurtbox/hitbox in lokalen Pixeln |
| P16TILESET | v1/v2, Tilegröße im Header, Anzahl, Transparenz, optional `colors=N`; pro Tile Solid-Flag und Hex-Pixel |
| P16TILEMAP v1 | JSON mit Größe in Zellen, `tile_size`, `tileset`, `fingerprint`, `rows`; -1 = leer |
| P16LAYERS | JSON v1/v2, vier Slots mit eigenen Tilebibliotheken; 8×8 Basiszellen |
| P16OBJECTS | Objektprojekt mit eingebetteter Map-Kopie; Export P16OBJECTS_DATA v1 mit IDs, Typen, Weltpixel-Rechtecken, `properties` |
| P16TRACK | Streckenprojekt; Export P16TRACK_DATA v1 mit `surface_rows`, `points`, `ground_layer`, `heading_convention` |

Tilemaps und Tilesets zusammen aufbewahren. Fingerprints verhindern versehentlich falsche Grafikzuordnung. Bei Grafikänderungen beide Dateien neu speichern. Objekt- und Track-Metadaten werden vom Spielcode interpretiert, nicht automatisch von der Engine. Die native Atlasgrenze bleibt 1024 Basistiles inklusive reservierter ID 0. Bei Versionswechsel zuerst eine Kopie öffnen und neu exportieren.

[Studio-Export](DE-Studio-Export) · [Objekte und Strecken](DE-Studio-Objekte-Strecken) · [Andere Asset-Formate](DE-Asset-Formate).
