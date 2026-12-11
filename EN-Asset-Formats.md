[Deutsch](DE-Asset-Formate) · [English](EN-Asset-Formats) · [Wiki / Home](Home)

# Graphics and animation formats

File extensions alone are insufficient to select a compatible decoder. Check the header, version, dimensions and target program.

| Format | Observed structure | Target |
| --- | --- | --- |
| `.p16img` | `# P16IMG 32x32`, 32 rows of 32 hex characters (1 character/pixel) | PY16OS icons; B-IMG |
| `.p16canvas` | `# P16CANVAS 256x224 v2`, 224 rows of 512 hex characters (2 characters/pixel) | Canvas256, Studio |
| `.p16mov` | `# P16MOV MULTIMEDIA v2`, sections include `# MUSIC -1`, `# BASE FRAMES` | Animation; only sample structure verified |
| `.p16sheet` | App Store sample `# P16SHEET 16x16 v2`, `# FRAMES: 8` | Not automatically equivalent to Studio sheets |

B-IMG edits 16×16 pixels and saves 32×32 by duplicating rows and columns. Color 7 appears as a checkerboard in its preview; this is not a global transparency rule. Canvas256 writes v2 even for higher indices, while Studio writes v3 from index 16 onward. Canvas256 reads rows with 1 or 2 hex characters per pixel and ignores header lines. Do not assume bidirectional compatibility. [Studio formats](EN-Studio-Formats).

Sources: [B-IMG](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py) · [Icon sample](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16img/heart.p16img) · [Canvas sample](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16canvas/boat.p16canvas) · [MOV sample](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16mov/test.p16mov) · [Sheet sample](https://github.com/ProfPlanloz/py16_appstore/blob/main/p16sheet/ball.p16sheet).
