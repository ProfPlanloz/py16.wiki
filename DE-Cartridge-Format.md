[Deutsch](DE-Cartridge-Format) · [English](EN-Cartridge-Format) · [Wiki / Home](Home)

# Cartridge-Spezifikation (.p16)

Die native Cartridge ist ein JSON-Objekt. Der folgende Aufbau beschreibt den Writer in `cart.py` (Schema 3), nicht eine unabhängige Norm. Die Werte `width` und `height` beziehen sich auf das Sprite-Sheet, nicht auf den Bildschirm.

| Feld | Bedeutung |
| --- | --- |
| `version`, `engine` | 3, `py-16` |
| `width`, `height` | je 256 |
| `sheet` | Base64 von 65.536 Palette-Indexbytes, zeilenweise; 87.384 Base64-Zeichen |
| `map` | 128 Zeilen mit je 128 Sprite-IDs (Layer 0) |
| `map_layers` | bis zu drei zusätzliche Maps (Layer 1–3); `null` für leere Layer |
| `flags` | 1024 Bytes als JSON-Zahlen, ein Flagbyte pro Sprite |
| `sfx`, `patterns`, `tracks` | Sound-Patches, Musikmuster und Track-Sequenzen |
| `samples` | Sample-Slots, eingebettete Audiodaten |
| `code` | Python-Quelltext |
| `code_file` | optionaler Pfad zum externen Python-Code oder `null` |
| `meta` | Metadaten, PDF-Cover und Handbuchdaten |

Pixelindex: `y * 256 + x`. Tile-ID: `tile_y * 32 + tile_x`. Die Map enthält IDs, keine Pixel; ID 0 wird beim normalen Map-Zeichnen ausgelassen. Flags sind Bitmasken (0–255). RGB-Palette wird nicht als eigene Cartridge-Palette gespeichert; bei doppelten RGB-Werten kann die Indexidentität beim Speichern verloren gehen.

```mermaid
flowchart LR
    A[JSON .p16] --> B[Base64 Sheet]
    A --> C[Map und Flags]
    A --> D[Audio und Samples]
    A --> E[Python und Metadaten]
```

Ältere Carts ohne `map_layers` erhalten leere Zusatzlayer; alte SFX-Patches bekommen ADSR/PWM-Standardwerte. Der Loader ist kein umfassender Schema-Validator. Vor dem Bearbeiten eine Kopie anlegen; `code_file` kann lokale Pfade verraten. Ein gültiges JSON ist kein Sicherheitsnachweis. [Prüfwerkzeug](DE-Cartridge-Pruefung) · [PDF-Format](DE-PDF-Format).

Quelle: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py).
