[Deutsch](DE-Web-Player) · [English](EN-Web-Player) · [Wiki / Home](Home)

# Web Player: Playing and embedding

The [PY16 Web Player](https://profplanloz.github.io/py16-web-player/) runs compatible cartridges in a browser without installing Python. Use trusted games from the [App Store](https://github.com/ProfPlanloz/py16_appstore). It is not a full console with editors.

## Embed a game on a website

```html
<iframe src="https://profplanloz.github.io/py16-web-player/?embed=1&amp;game=games%2Fpong.p16"
        title="PY16 Pong" style="width:100%;height:820px;border:0"
        allow="autoplay; fullscreen; gamepad" allowfullscreen></iframe>
```

`embed=1` enables compact layout, `game=` selects a game URL, `controls=0` hides touch controls. External files must be directly accessible via HTTPS with CORS enabled. Visitors confirm execution. To self-host, copy the full `docs/` directory including `engine/` to a static web server. Browser audio, gamepads and performance vary; external CDNs may be required. Do not host sensitive application data on the same origin.

[Web Player README](https://github.com/ProfPlanloz/py16-web-player/blob/main/README.md) · [Safety](EN-Safety).
