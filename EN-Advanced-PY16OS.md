[Deutsch](DE-PY16OS-Fortgeschritten) · [English](EN-Advanced-PY16OS) · [Wiki / Home](Home)

# Advanced PY16OS application development

The [plugin basics](EN-PY16OS-Plugins) introduce `APP`, `init`, `update` and `draw`. The following patterns are good practice from the App Store apps, not additional operating-system APIs.

## Window state

PY16OS creates exactly one window per plugin, with its own `win` dictionary. Still create mutable lists, dictionaries and queues in `init(win)` rather than as globals: the code stays testable, and a second plugin built from the same template shares no state. Share constants only. Use unique `APP["id"]` values; the App Store ID need not be identical. `icon`, `min_w` and `min_h` are optional (see [plugin interface](EN-PY16OS-Plugins)).

| Callback | Responsibility |
| --- | --- |
| `init(win)` | Initial state, once on load |
| `update(win, lx, ly, mp, msp, mh)` | Mouse clicks in the window and state changes; runs only on mouse input |
| `draw(win, wx, wy, ww, wh, active)` | Rendering within the window; runs every frame, so it also collects finished background results |

Local coordinates originate at the window's top-left corner; the first 14 pixels are its title bar. `mp` is a left click (also Z, Space or Enter), `msp` a right click (also X) and `mh` the held left button. PY16OS calls `update` only when the window is clicked or the button is held; `draw` runs every frame. Anything that should continue without a click (animations, results from threads) therefore belongs in `draw`.

## Data and lifecycle

- Write settings on a specific change rather than every frame. Use an app-specific file and back up data before changing formats.
- Store a schema version; check types, sizes and values when loading. Report invalid files without silently overwriting them.
- Keep file access and network requests out of `draw`; only collect finished results there. See [network apps](EN-Network-Apps) for long-running work.
- Avoid private game loops, `py16.run()` and global camera changes in plugins. Plugins are not standalone cartridges.
- `clip()` resets to the viewport, not the preceding window clip. Check that the OS renderer restores its own clipping afterward.

## Practical workflow

1. Start with the [counter app](EN-PY16OS-App).
2. Add a button and a state variable.
3. Check movement, focus changes, overlap and closing. There is no close callback: closing only hides the window, and the state in `win` is kept.
4. Put the file in the `apps/` folder and load it with `RELOAD` in the terminal (see [Install](EN-PY16OS-App#install)).

Sources: [Calendar](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py), [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py), [News](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/news_app/news_app.py).

---

[Developer workshop](EN-Workshop)
