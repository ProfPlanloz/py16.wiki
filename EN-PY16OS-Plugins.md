[Deutsch](DE-PY16OS-Plugins) · [English](EN-PY16OS-Plugins) · [Wiki / Home](Home)

# PY16OS: plugin interface

The interface is defined by the PY16OS plugin loader ([`py16os.py`](https://github.com/ProfPlanloz/py16/blob/main/py16os.py), section PLUGIN-SYSTEM; the App Store cartridge contains the same code). Every `.py` file in the `apps/` folder is an app.

| Element | Role |
| --- | --- |
| `APP` | Required. Dictionary with `id` (required, unique), `name` (uppercased, max. 10 characters), `w`, `h` (default 140 × 110), `resizable`, `min_w`, `min_h` (default 60 × 50) and optional `icon` |
| `init(win)` | Optional. Called once on load with the window dictionary |
| `update(win, lx, ly, mp, msp, mh)` | Required. Runs only on mouse input inside the window. `lx`, `ly`: position relative to the window's top-left corner; `mp`: left click (also Z, Space, Enter); `msp`: right click (also X); `mh`: left button held |
| `draw(win, wx, wy, ww, wh, active)` | Required. Runs every frame while the window is visible and not minimized; absolute window coordinates, width, height, active status |

The App Store apps reserve the first 14 pixels of window height for the title bar. Content begins at `wy + 14`; input hitboxes use the same local offset. `py16.clip(wx, wy + 14, ww, wh - 14)` constrains output (with the normal full-screen camera); reset clipping afterwards. Do not start a separate `py16.run()` loop inside the app. Keep per-window state in `win`, not global variables, and handle resizing. Do not assume a unique working directory: existing apps use relative paths.

## Loading, errors and icons

- PY16OS loads `apps/*.py` at startup. In the terminal (CMD), `RELOAD` loads new files and `APPS` lists the loaded plugins.
- If `APP` or `APP["id"]` is missing, the ID is already taken, or `update` or `draw` is missing, the file is skipped; `RELOAD` shows the reason.
- PY16OS catches exceptions. An error in `draw` makes the window show PLUGIN ERROR and the start of the message; errors in `update` and `init` are silently ignored.
- Each plugin gets exactly one window. Closing only hides it; there is no close callback and the state in `win` is kept.
- Icon: first `APP["icon"]` (path relative to `apps/`), then `apps/<filename>.p16img`, then `apps/<id>.p16img`. On first load PY16OS puts the icon on the desktop; afterwards use right-click and ADD.

Some apps import `tr` from `__main__` with a fallback; this is not a guaranteed localization API. Do not invent missing OS functions. [First app](EN-PY16OS-App) · [Advanced](EN-Advanced-PY16OS) · [Safety](EN-Safety).

Sources: [py16os.py](https://github.com/ProfPlanloz/py16/blob/main/py16os.py) · example apps: [Calendar](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py) · [B-IMG](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py) · [Sheets](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/sheets_app/sheets_app.py).
