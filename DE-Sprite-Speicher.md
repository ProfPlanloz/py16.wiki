[Deutsch](DE-Sprite-Speicher) · [English](EN-Sprite-Memory) · [Wiki / Home](Home)

# Sprite-Speicher und Atlas

Das 256 × 256 Pixel große Sheet enthält 32 × 32 Basiskacheln. Jede Kachel hat 8 × 8 Pixel. IDs laufen von links nach rechts, dann in der nächsten Zeile weiter.

| | Spalte 0 | Spalte 1 | Spalte 2 | ... | Spalte 31 |
| --- | --- | --- | --- | --- | --- |
| Zeile 0 | 0 | 1 | 2 | ... | 31 |
| Zeile 1 | 32 | 33 | 34 | ... | 63 |
| Zeile 2 | 64 | 65 | 66 | ... | 95 |
| Zeile 31 | 992 | 993 | 994 | ... | 1023 |

Ein 16 × 16 Sprite ab ID 34 verwendet die IDs 34, 35, 66 und 67. `spr(34, 80, 60, 2, 2)` zeichnet diese als zusammenhängendes Rechteck. Die vier IDs 34–37 wären dagegen eine 32 × 8 Zeile.

```python
sid = 34
sx, sy = (sid % 32)*8, (sid // 32)*8
# (16, 8) im Sprite-Sheet
assert (sx, sy) == (16, 8)
```

## Speicherbudget

| Größe | Basiskacheln pro Frame | Beispiel: 8 Frames |
| --- | ---: | ---: |
| 8 × 8 | 1 | 8 |
| 16 × 16 | 4 | 32 |
| 32 × 32 | 16 | 128 |
| 32 × 64 | 32 | 256 |
| 64 × 64 | 64 | 512 |

Die 1024 Slots werden von Figuren und Map-Grafiken gemeinsam genutzt. Vier Map-Layer sind **keine vier separaten Atlanten**. ID 0 wird von `draw_map()` übersprungen; reserviere sie für leere Zellen. Für große Frames muss das Rechteck vollständig in das Sheet passen, sonst schneidet `spr()` den Bereich ab. Ein 64 × 64 Frame benötigt beispielsweise mindestens acht freie Spalten und acht freie Zeilen.

Plane Atlas-Blöcke für Umgebung, Figuren, Effekte und UI; behalte freie Slots für neue Assets. [Studio Native Export](DE-Studio-Export) prüft den Platzbedarf. Die RGB-Farbkey-Transparenz kann identische RGB-Werte betreffen; reine schwarze Sprite-Pixel können transparent sein.

---

Quellcode: [sprites.py](https://github.com/ProfPlanloz/py16/blob/main/py16/sprites.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py)
