[Deutsch](DE-Studio-Grafik) · [English](EN-Studio-Graphics) · [Wiki / Home](Home)

# Studio: Canvas, Sprites und Farben

Diese Anleitung bezieht sich auf Studio 1.9. Siehe [Installation und Überblick](DE-Studio). Über **Language** Deutsch oder English auswählen, speichern und Studio neu starten.

## Canvas Studio

1. Bild öffnen. Die Konvertierung arbeitet auf 256 × 224 Pixeln.
2. Kontrast, Sättigung und Schärfe anpassen. Zunächst ohne Dithering vergleichen.
3. Ein Farbbudget von 16, 32, 64, 128 oder 256 wählen. **Standard** nutzt die ersten N Paletteneinträge, **Optimiert** wählt passende native Indizes aus der gesamten festen Palette.
4. `.p16canvas` speichern und optional PNG in 1–4-facher Größe exportieren. Die Datei enthält Indizes, keine neue RGB-Palette. Batch-Konvertierung ist möglich.

## Sprite Studio

1. PNG, Video oder Ordner mit PNG-Einzelframes öffnen. Transparente PNGs brauchen keinen Chroma Key; für Greenscreen/Bluescreen Key und Schwellwert wählen.
2. Breite und Höhe auswählen. Studio kann bis zu 128 Pixel pro Achse verarbeiten; native Animationsframes auf maximal 64 × 64 beschränken. Für Videos Abtast-FPS (nicht höher als Quelle), Zeitbereich und ggf. Crop einstellen. Bei PNG-Sequenzen bestimmt FPS die Wiedergabegeschwindigkeit.
3. Tracking: `none` behält Position, `x` zentriert horizontal, `xy` fixiert zusätzlich die Unterkante. Für Sprünge eher `x` oder `none`; für Laufzyklen `xy` ausprobieren. Für mehrere Animationen dieselben Crop-/Zellgrößen nutzen. Auto-Crop und fester Crop sind Alternativen.
4. Konvertieren, Timeline prüfen, leere Frames entfernen oder gewünschten Framebereich behalten. Pivot in Zellpixeln festlegen (Standard unten mittig). FPS/Pivot lassen sich auch direkt auf geladene Sheets anwenden.
5. Im Pixel-Editor ausgewählten Frame nachbearbeiten. **Apply** übernimmt in den Speicher, danach Sheet speichern. Undo/Redo im Dialog umfasst 64 Transaktionen.
6. Optional Collision, Hurtbox und Hitbox pro Frame einzeichnen und als `.p16collisions.json` speichern. Diese Rechtecke relativ zur Zelle werden nicht automatisch vom Spiel ausgewertet; beim Spiegeln ebenfalls spiegeln. Grafiken als `.p16sheet…` oder PNG sichern.

## Farben und Transparenz

Studio 1.6+ unterstützt optimierte Farbwahl und Bayer 4×4 statt Floyd–Steinberg. Optimierung verwendet dieselben nativen Farb-Indizes und reduziert nicht den Atlas-Speicher (ein Byte je Pixel). Index 00 ist für transparente Sprites der Color Key; sichtbares reines Schwarz kann beim nativen Export problematisch sein. Ein Canvas darf Index 00 als Schwarz verwenden. Die 256 Slots sind nicht alle unterschiedliche RGB-Werte. Die Farbpalette wird nicht als frei definierbare RGB-Palette in der Cartridge gespeichert.

**Colors …** zeigt Indizes und Pixelanzahlen. Prüfe bei Animationen Flimmern; probiere Optimiert mit 32 oder 64 Farben und ohne Dithering oder mit Bayer. Bereits gespeicherte Grafiken werden beim Öffnen nicht neu quantisiert.

[Native export](DE-Studio-Export) · [Studio-README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md)
