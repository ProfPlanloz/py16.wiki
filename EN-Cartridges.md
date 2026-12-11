[Deutsch](DE-Cartridges) · [English](EN-Cartridges) · [Wiki / Home](Home)

# Cartridges & PDF

## Cartridge formats

| Format | Meaning |
| --- | --- |
| `.p16` | Native cartridge with code and assets |
| `.pdf` | Readable manual with embedded cartridge |
| `.py` | Python source for development |
| `.p16archiv` | Separate archive format used by the PY16 archive tool |

An arbitrary PDF is not a PY16 game. It must contain a compatible cartridge attachment. PDF cartridges do not provide copy protection or a security sandbox.

## Saving and loading

- **F5:** Saves `.p16` and, with PDF dependencies installed, `.pdf`.
- **F8:** Loads the cartridge, preferring the PDF version if available. In the code editor, you can load and inspect code before running it.
- **F9:** Runs or reloads code. Only execute it after review.
- **F7:** Opens the PDF editor for cover, title, author, styling and manual images.

## Your own PDF manual

Add a block like this to the game code:

```python
# @manual
# @description
# My first game.
# @controls
# Arrow keys: Move
# @credits
# Author: Your name
# @end
```

Use `# @image 1` to insert the first manual image added in the PDF editor. `# @page` starts a new page. F5 exports the cartridge with the manual. Install `py-16[pdf]` for PDF export.

File format details: [Cartridge specification (.p16)](EN-Cartridge-Format).

Next: [Editors](EN-Editors).
