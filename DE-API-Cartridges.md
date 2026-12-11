[Deutsch](DE-API-Cartridges) · [English](EN-API-Cartridges) · [Wiki / Home](Home)

# API: Cartridges und Laufzeit

Cartridges enthalten ausführbaren Python-Code. Lade nur vertrauenswürdige Dateien; PDF ist kein Sandbox- oder Kopierschutzformat.

| `py16` API | Beschreibung |
| --- | --- |
| `save_cart(filename="cart.p16")` | Aktuellen Zustand als Cartridge speichern. |
| `load_cart(filename="cart.p16")` | Cartridge-Daten aus P16/PDF laden. |
| `export_pdf(filename, title=None, author=None)` | PDF inklusive Handbuch und eingebetteter Cartridge exportieren. |
| `get_cart_cover(pdf_path, cell_w=64, cell_h=48)` | Cover als 2D-Palettenindex-Array oder None. |
| `run_cart(path)` | Aktuelle Cartridge durch eine andere ersetzen. |
| `push_cart(path)` | Neue Cartridge starten und vorherige auf Stack behalten. |
| `pop_cart()` | Vorherige Cartridge wiederherstellen. |
| `cart_stack_depth()` | Tiefe des Cartridge-Stacks. |
| `current_cart_file()` | Datei der aktuellen Cartridge. |
| `go_to_bios()` | BIOS für nächsten Frame anfordern. |
| `set_code_file(path)` | Code-Editor an externe Python-Datei binden. |
| `set_cart_code(code_text)` | Cartridge-Code und Editor-Puffer setzen. |

## Beispiel

```python
import py16

def update():
    if py16.btnp('z'):
        py16.push_cart("game.p16")  # trusted local file
    if py16.btnp('x'):
        py16.go_to_bios()
```

Dieses Fragment gehört in eine bereits laufende Cartridge. PDF-Export benötigt die optionalen PDF-Abhängigkeiten; Cover-Vorschau benötigt PyMuPDF und Pillow.

Siehe auch: [API-Referenz](DE-API) · [Cartridges & PDF](DE-Cartridges) · [Cartridge-Spezifikation (.p16)](DE-Cartridge-Format)

---

Quellcode: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_runtime.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_runtime.py) · [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py)
