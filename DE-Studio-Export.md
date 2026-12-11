[Deutsch](DE-Studio-Export) · [English](EN-Studio-Export) · [Wiki / Home](Home)

# Studio: Nativer Export und Dateiformate

## Eine Vorschau-Cartridge erzeugen

1. In Sprite Studio eine kurze Animation mit Frames ≤64×64 erstellen. In **Native export** **Current sprite** oder **Open sheet** wählen, Namen vergeben und ggf. passende Collision-JSON laden.
2. Mit **Current map / Open map** eine Map zu Layer 0–3 hinzufügen oder **Use layer project** für alle vier Ebenen. Animationen bleiben dabei erhalten. Grafikdaten sind Snapshots: nach Bearbeiten erneut importieren.
3. Atlas-Auslastung prüfen. 1024 Basistiles inklusive reservierter ID 0; Animationen benötigen zusammenhängende Rechtecke. Exakte Duplikate können geteilt werden. Der Greedy-Compiler garantiert keine optimale Packung; bei Platzproblemen kürzere Animationen, kleinere Sprites oder weniger einzigartige Tiles wählen.
4. **Save new .p16 preview cartridge** erzeugt eine neue Cartridge (v3) mit Sprite-Sheet, Map-Layern, Flags und Vorschaucode. Die bestehende Cartridge wird nicht überschrieben. **Save atlas as PNG** ist optional.
5. `.p16` in den [Cartridge-Ordner](DE-Spielen) kopieren, BIOS öffnen und Vorschau starten. Pfeiltasten scrollen, Z wechselt Animationen. Grafik und Flags im nativen Spiel testen. Die Vorschau enthält keine Spielphysik, Audio oder fertige Spiellogik.

## Dateiformate im Überblick

| Endung | Inhalt und Hinweise |
| --- | --- |
| `.p16canvas` | 256×224 Canvas; v2 für 00–0F, v3 für höhere Indizes |
| `.p16sheet32x64` (Beispiel) | Animation; v1 16 Farben, v2 erweiterter Indexbereich |
| `.p16collisions.json` | Rechtecke pro Frame, getrennt von Grafik |
| `.p16tileset` | Tile-Bibliothek mit Solid-Flags; v2 erweiterte Farben |
| `.p16tilemap` | JSON-Map v1; zugehöriges Tileset und Fingerprint |
| `.p16layers` | Vier Layer samt Bibliotheken; v2 erweiterte Farben |
| `.p16objects` | Map-Kopie und Objektmetadaten |
| `.p16track` | Trackprojekt mit Grafik, Oberflächen und Punkten |
| `.p16` | Native Vorschau-Cartridge; keine Studio-Projektdatei |

## Fehler vermeiden

- Ältere Studio-Versionen lesen neue Farbformate ggf. nicht. Für Kompatibilität Standardmodus mit 16 Farben exportieren.
- Native Compiler können opakes Schwarz in Tiles ablehnen (RGB Color Key). Transparentes 00 und sichtbare dunkle Farben unterscheiden.
- Bei fehlendem Platz im Atlas werden die vorherigen Exportdaten nicht ersetzt. Prüfe die Meldung und reduziere Assets.
- Objekt- und Track-JSON gehören zur Spiellogik. Für mehrteilige Projekte [PY16 Archiv](DE-Archiv) nutzen, nicht voraussetzen, dass Studio die Daten automatisch in PDFs integriert.

[Studio-README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md) · [Native Export-Quellcode](https://github.com/ProfPlanloz/py16_studio/blob/main/py16studio/native_export.py)

Siehe auch: [Studio-Projektformate](DE-Studio-Formate)
