[Deutsch](DE-Asset-Formate) · [English](EN-Asset-Formats) · [Wiki / Home](Home)

# Grafik- und Animationsformate

Dateiendungen allein reichen nicht, um einen kompatiblen Decoder zu wählen. Prüfe Header, Version, Dimensionen und Zielprogramm.

| Format | Beobachtete Struktur | Ziel |
| --- | --- | --- |
| `.p16img` | `# P16IMG 32x32`, 32 Zeilen à 32 Hex-Zeichen (1 Zeichen/Pixel) | PY16OS-Icons; B-IMG |
| `.p16canvas` | `# P16CANVAS 256x224 v2`, 224 Zeilen à 512 Hex-Zeichen (2 Zeichen/Pixel) | Canvas256, Studio |
| `.p16mov` | `# P16MOV MULTIMEDIA v2`, Abschnitte u.a. `# MUSIC -1`, `# BASE FRAMES` | Animation; nur Beispielstruktur verifiziert |
| `.p16sheet` | App-Store-Beispiel `# P16SHEET 16x16 v2`, `# FRAMES: 8` | Nicht automatisch gleich dem Studio-Sheet |

B-IMG bearbeitet 16×16 Pixel und speichert 32×32 durch Verdopplung von Zeilen und Spalten. Farbe 7 wird dort in der Vorschau als Schachbrett dargestellt; das ist keine globale Transparenzregel. Canvas256 schreibt v2 auch mit höheren Indizes, während Studio ab Index 16 v3 schreibt. Canvas256 liest Zeilen mit 1 oder 2 Hex-Zeichen pro Pixel und ignoriert Header-Zeilen. Kompatibilität in beiden Richtungen nicht voraussetzen. [Studio-Formate](DE-Studio-Formate).

Quellen: [B-IMG](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py) · [Icon-Beispiel](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16img/heart.p16img) · [Canvas-Beispiel](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16canvas/boat.p16canvas) · [MOV-Beispiel](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16mov/test.p16mov) · [Sheet-Beispiel](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16sheet/ball.p16sheet).
