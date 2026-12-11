[Deutsch](DE-Rundgang) · [English](EN-Visual-Tour) · [Wiki / Home](Home)

# Visual tour

## What PY16 looks like

![Gameplay from the main repository](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf4.gif)

![Second gameplay example](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf5.gif)

These images come from the [project README](https://github.com/ProfPlanloz/py16/blob/main/README.md). They show gameplay, not editor screenshots. The following diagram illustrates navigation rather than reproducing the interface.

```mermaid
flowchart TD
  B[BIOS] -->|Enter| G[Game]
  B -->|F6| C[Code editor]
  G -->|F1 / F2| A[Sprites and maps]
  G -->|F3 / F4 / F10| S[Sound music samples]
  G -->|F6| C
  C -->|F9| G
  G -->|F7| P[PDF editor]
  G -->|F5| F[Save cartridge]
  G -->|F12| B
```

## First tour

1. Start the console and choose a trusted game in the BIOS.
2. Open F1, select a sprite ID, paint with the left mouse button and erase with the right. Arrow keys change the ID.
3. Open F2 and select layer 1–4. Left-click paints a tile; right-click erases it.
4. F3/F4 open tracker editors; F10 opens samples. F6 opens code and F9 reloads it.
5. F7 prepares the PDF; F5 saves. F11 toggles fullscreen, F12 returns to BIOS.

Work on a test copy. Editors modify the active cartridge data. See the [editor guide](EN-Editors).

Ctrl+R starts and stops a gameplay recording; files go to `~/.py16/recordings/`.

---

Source: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [editors.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors.py)
