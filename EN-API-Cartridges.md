[Deutsch](DE-API-Cartridges) · [English](EN-API-Cartridges) · [Wiki / Home](Home)

# API: Cartridges and runtime

Cartridges contain executable Python code. Load only trusted files; PDF is not a sandbox or copy-protection format.

| `py16` API | Description |
| --- | --- |
| `save_cart(filename="cart.p16")` | Save current state as cartridge. |
| `load_cart(filename="cart.p16")` | Load cartridge data from P16/PDF. |
| `export_pdf(filename, title=None, author=None)` | Export PDF with manual and embedded cartridge. |
| `get_cart_cover(pdf_path, cell_w=64, cell_h=48)` | Cover as 2D palette-index array or None. |
| `run_cart(path)` | Replace current cartridge with another. |
| `push_cart(path)` | Start cartridge and retain previous on stack. |
| `pop_cart()` | Restore previous cartridge. |
| `cart_stack_depth()` | Cartridge stack depth. |
| `current_cart_file()` | Current cartridge file. |
| `go_to_bios()` | Request BIOS for next frame. |
| `set_code_file(path)` | Bind code editor to external Python file. |
| `set_cart_code(code_text)` | Set cartridge code and editor buffer. |

## Example

```python
import py16

def update():
    if py16.btnp('z'):
        py16.push_cart("game.p16")  # trusted local file
    if py16.btnp('x'):
        py16.go_to_bios()
```

This fragment belongs in an already running cartridge. PDF export requires optional PDF dependencies; cover previews require PyMuPDF and Pillow.

See also: [API reference](EN-API) · [Cartridges & PDF](EN-Cartridges) · [Cartridge specification (.p16)](EN-Cartridge-Format)

---

Source code: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_runtime.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_runtime.py) · [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py)
