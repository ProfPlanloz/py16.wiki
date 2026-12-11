[Deutsch](DE-Code-PDF-Editor) · [English](EN-Code-PDF-Editor) · [Wiki / Home](Home)

# Code and PDF editors

## F6 – Code

Edit the Python callbacks `init`, `update`, `draw`. Ctrl+C/X/V handles the clipboard, Ctrl+Z/Y undoes or redoes edits, Ctrl+F searches, Tab/Shift+Tab indents or unindents. Ctrl+S writes the external Python file; F9 reloads code. For unfamiliar cartridges, open F6 first and use F8 to load without executing; review code before F9. This is not a sandbox.

## F7 – PDF

| Tab | Purpose |
| --- | --- |
| META | Title, author, cover type (sheet/map/screenshot/custom) |
| STYLE | Colors, font family, size, bold/italic/underline |
| IMAGE | Custom PNG/JPG cover (max 200 KB) |
| MANUAL | Up to 16 manual images with captions |

Tab/Shift+Tab switches tabs; arrows select fields or values, Space toggles boolean options. Ctrl+V pastes text. Enter loads an image from a path field. Drag & drop on IMAGE sets the cover, on other tabs adds a manual image. Ctrl+G in MANUAL adds the game frame captured when the editor opened. Left/right arrows reorder images; Del removes the selected image. Ctrl+S saves `.p16` and `.pdf`.

## Manual from code

```python
# @manual
# @description
# Collect all the stars!
# @image level.png
# @controls
# Arrows : Move
# @credits
# Author: Me
# @end
```

`# @page` inserts a page break; `# @image 2 50%` places image 2 at half page width. Names are safer than numbers when reordering images. Unplaced images appear at the end. PDF export needs optional PDF dependencies.

[Cartridges](EN-Cartridges) · [Safety](EN-Safety)

---

Source code: [code_editor.py](https://github.com/ProfPlanloz/py16/blob/main/py16/code_editor.py) · [editor_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editor_pdf.py)
