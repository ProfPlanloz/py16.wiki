[Deutsch](DE-Studio-Level) · [English](EN-Studio-Levels) · [Wiki / Home](Home)

# Studio: Tilesets, Tilemaps und Layer

## Tileset Studio – ein Level erstellen

1. **Load demo** öffnet ein Beispielle­vel. Alternativ ein Bild oder Canvas importieren und Tilegröße 8, 16 oder 32 wählen. Zielbreite/-höhe 0 behalten Originalpixel; beide positive Werte skalieren. Nicht passende Bildränder werden aufgefüllt.
2. Identische Tiles zusammenführen, wenn die Option aktiv ist. Auswahl in der Bibliothek: links malen, rechts löschen, mittlere Maustaste oder Shift+Linksklick übernimmt Tile unter Cursor.
3. **Solid / collision** markiert ein Tile als fest; alle Instanzen erben die Eigenschaft. **Show collisions** visualisiert diese, simuliert keine Physik.
4. **Edit tile pixels …** verändert das ausgewählte Tile und damit alle Instanzen, nicht dessen ID oder Flag. Nach Änderung Map und Tileset gemeinsam speichern: Tilemap enthält einen Fingerprint der Grafikbank.
5. **Save level + tileset** erzeugt `.p16tilemap` und `.p16tileset`. Beide zusammen aufbewahren. PNG-Export enthält nur die Grafik. `-1` ist im Studio eine leere Zelle; beim nativen Export ist ID 0 reserviert.

## Layer Studio – vier Ebenen

1. **New** oder **Demo**. Aktiven Layer 0–3 auswählen. **Use current tilemap**, **Open tilemap** oder **Tileset as empty layer** importiert in den aktiven Layer. 16×16/32×32 werden in native 8×8-Tiles zerlegt, ohne Skalierung.
2. Tiles malen, löschen, aufnehmen. Sichtbarkeit, Solo, Raster und Zoom sind Vorschauoptionen. Nur der aktive Layer wird bearbeitet. Undo/Redo umfasst bis zu 24 Schritte (Map, Flags, Import, Größenänderung).
3. Maximal 128 × 128 native Zellen (1024 × 1024 Pixel). Verkleinern nur, wenn keine belegte Zelle verloren geht. Jeder Layer besitzt seine eigene Grafikbibliothek.
4. **Save project** erzeugt `.p16layers` mit allen vier Karten und Bibliotheken; **Export layers separately** erzeugt zusammengehörige Map-/Tileset-Paare. **Composite PNG** zeigt sichtbare Layer ohne Raster oder Kollisionsmarkierung.
5. In **Native export** über **Use layer project** alle Ebenen übernehmen. Versteckte Layer werden mit exportiert. Zeichenreihenfolge, Kamera, Parallax und Kollision definiert dein Spiel.

## Native Grenzen

Alle Layer und Animationen teilen einen 256 × 256 Atlas mit 1024 IDs à 8 × 8 Pixel inklusive reservierter ID 0. Die Studio-Bibliothek kann mehr Tiles enthalten als in die Konsole passen. Große Tiles erhöhen die native Zellzahl. Der Compiler führt identische Basistiles nur bei gleicher Solid-Eigenschaft zusammen. Flag 0 ist eine Kollisionskonvention, keine automatische Physik.

[Native export](DE-Studio-Export) · [RPG-Beispiel](DE-Rollenspiel) · [Studio-README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
