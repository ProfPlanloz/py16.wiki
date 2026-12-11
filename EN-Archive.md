[Deutsch](DE-Archiv) · [English](EN-Archive) · [Wiki / Home](Home)

# PY16 Archiv: Publishing games

[p16archiv](https://github.com/ProfPlanloz/py16_archiv) (README v2.2.0) packs files into `.p16archiv` archives and creates self-extracting SFX cartridges for modular games. The GUI requires Python 3.9+ and Tkinter. Run from the package's parent folder:

```bash
python3 -m p16archiv
```

## Distribute a modular game

1. Add Folder: add the entire project folder.
2. Detect: choose the Python starter and exclude cache files.
3. Customize SFX design and manual if needed.
4. Choose SFX compression AUTO or ZLIB; save as SFX cart `.py`.
5. Open the Python cartridge in PY16, press F5 to save `.p16` and `.pdf`; F7 edits PDF metadata.
6. When opening the SFX cart, press Z/A to extract, then Z/A again to start.

Desktop compression offers STORE, ZLIB, LZMA, BZIP2 and AUTO; SFX compression offers STORE, ZLIB and AUTO. Verify Archive checks file hashes and paths without executing code. Integrity checks do not establish author trust. Existing differing files are not overwritten; on errors, back up data and inspect the installation folder. SFX PDFs may require the native runtime; Web Player compatibility is not general.

[Archive README](https://github.com/ProfPlanloz/py16_archiv/blob/main/README.md) · [Safety](EN-Safety).
