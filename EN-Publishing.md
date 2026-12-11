[Deutsch](DE-Veroeffentlichung) · [English](EN-Publishing) · [Wiki / Home](Home)

# Publishing and distributing games

## Choose a target format

| Target | Format | Notes |
| --- | --- | --- |
| Native console | `.p16` | Code and assets in a cartridge |
| Game plus manual | `.pdf` | Embedded cartridge, cover, manual |
| Multi-file project | SFX cartridge via PY16 Archiv | Extract and launch on native console |
| Website | Compatible cartridge and Web Player | Observe browser limitations |
| Studio production | `.p16layers`, `.p16sheet*`, other assets | Not complete games |

## Release checklist

- [ ] Document version, title, author, license and controls.
- [ ] Launch from a fresh copy, not only inside the editor.
- [ ] Test restart, ending, save data and missing files.
- [ ] Save with F5 or export PDF; load the resulting cartridge separately.
- [ ] Check PDF manual, cover, embedded cartridge and images.
- [ ] Declare native dependencies and required Python version.
- [ ] Test the actual Web Player separately if offering a browser build.
- [ ] Check distribution rights for your own and third-party assets.
- [ ] Exclude private data, credentials, absolute developer paths and test files.

## PDF manual

```python
# @manual
# @description
# A short game description.
# @controls
# Arrows: Move
# Z: Action
# @credits
# Author: Your name
# @end
```

F7 edits the cover and images; `@image` references manual images. Check output in a PDF viewer, then load it into PY16. A PDF cartridge is neither a sandbox nor copy protection.

## Distribution

Publish a GitHub release containing the version, release notes and downloads. The [App Store library](https://github.com/ProfPlanloz/py16_appstore) contains an `index.json` with metadata such as name, license and file paths. Listing a game is a separate editorial change; this guide does not modify the store. See [Archiv guide](EN-Archive), [Web Player guide](EN-Web-Player) and [safety](EN-Safety).

---

Source: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_pdf.py)
