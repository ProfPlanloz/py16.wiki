[Deutsch](DE-PY16OS-App) · [English](EN-PY16OS-App) · [Wiki / Home](Home)

# Writing a PY16OS desktop app

This small counter app shows the PY16OS plugin interface. ADD increments the counter; RESET clears it. It is a plugin, not a standalone cartridge.

## Install

1. Save the file as `wiki_counter_app.py` in the `apps/` folder of the working directory you start PY16 from. If the folder is missing, PY16OS creates it at startup, together with an `example.py` template.
2. Restart PY16OS or type `RELOAD` in the terminal (CMD). `APPS` lists all loaded plugins.
3. On first load PY16OS puts the icon on the desktop automatically. If you deleted it, right-click the desktop and choose ADD COUNTER.

A plugin error does not crash PY16OS. An error in `draw` makes the window show PLUGIN ERROR and the start of the message; errors in `update` are silently ignored. So also test the logic without the OS, as in the [unit tests](EN-Cartridge-Tests).

## Code

File: [examples/wiki/wiki_counter_app.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/wiki_counter_app.py)

```python
APP = {"id": "wiki_counter", "name": "COUNTER", "w": 120,
       "h": 80, "resizable": False}

def init(win):
    win["count"] = 0

def update(win, lx, ly, mp, msp, mh):
    if mp and 8 <= lx < 64 and 42 <= ly < 58:
        win["count"] += 1
    if mp and 72 <= lx < 112 and 42 <= ly < 58:
        win["count"] = 0

def draw(win, wx, wy, ww, wh, active):
    import py16
    py16.clip(wx, wy + 14, ww, wh - 14)
    try:
        py16.rectfill(wx, wy + 14, ww, wh - 14, 6)
        py16.text(str(win["count"]), wx + 8, wy + 25, 1)
        py16.rectfill(wx + 8, wy + 42, 56, 16, 11)
        py16.text("ADD", wx + 12, wy + 47, 1)
        py16.rectfill(wx + 72, wy + 42, 40, 16, 8)
        py16.text("RESET", wx + 76, wy + 47, 7)
    finally:
        py16.clip()
```

## Testing and extending

- `init` stores state in the `win` dictionary, not in globals. PY16OS calls `init` once on load and creates exactly one window per plugin.
- Local hitboxes and visible rectangles must match when the window moves.
- Drawing should not simulate clicks or save data. Clipping is reset afterwards.
- Use JSON with a unique filename for settings, validate input and protect existing files. Avoid unnecessary network or system permissions.

[Plugin interface](EN-PY16OS-Plugins).
