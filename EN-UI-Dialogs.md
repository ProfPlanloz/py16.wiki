[Deutsch](DE-UI-Dialoge) · [English](EN-UI-Dialogs) · [Wiki / Home](Home)

# User interfaces, windows, buttons and dialogs

A good 256×224 interface requires clear states, short labels and consistent hit boxes. These are design patterns, not built-in console widgets.

## Shared geometry

The [pixel app](EN-Pixel-Tool) defines `UNDO`, `CLEAR`, `YES` and `NO` as `(x, y, w, h)`. The same rectangles drive rendering and hit testing. Left/top edges are inclusive, right/bottom exclusive. Draw relative to `wx, wy`, test input relative to `lx, ly`. Reserve a 14-pixel title bar according to the observed app convention.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Confirm: CLEAR
    Confirm --> Normal: NO / right click
    Confirm --> Normal: YES / clear and store undo
```

## Dialog rules

| State | Behavior |
| --- | --- |
| Normal | Buttons and canvas respond |
| Confirmation | Only dialog actions respond; other input is discarded |
| Busy | Block new requests and show progress or previous results |
| Error | Short message and deliberate retry |

Draw the dialog last. Give it its own rectangles and return from `update` after handling modal input. Never delete user files on error. `draw` should not change application state, even when called repeatedly. For larger layouts, test minimum size and clipping after moving the window. The 3×5 font uses about four pixels per character; test long strings and stick to supported glyphs.

## Test matrix

- Click a corner, just outside and at a shared button edge.
- Move the window; identical local input should have identical effects.
- Cancel a dialog; original state remains intact.
- On the actual OS version, verify that focus changes and closing cannot leave a stroke or dialog active.

Real app examples: [Calendar modal](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py) and [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py).

---

[Developer workshop](EN-Workshop)
