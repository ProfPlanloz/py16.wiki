[Deutsch](DE-Web-Player) · [English](EN-Web-Player) · [Wiki / Home](Home)

# Web Player: Spielen und Einbetten

Im [PY16 Web Player](https://profplanloz.github.io/py16-web-player/) kannst du kompatible Cartridges im Browser spielen, ohne Python zu installieren. Verwende vertrauenswürdige Spiele aus dem [App Store](https://github.com/ProfPlanloz/py16_appstore). Der Player ist keine vollständige Konsole mit Editoren.

## Spiel auf einer Website einbetten

```html
<iframe src="https://profplanloz.github.io/py16-web-player/?embed=1&amp;game=games%2Fpong.p16"
        title="PY16 Pong" style="width:100%;height:820px;border:0"
        allow="autoplay; fullscreen; gamepad" allowfullscreen></iframe>
```

`embed=1` aktiviert ein kompaktes Layout, `game=` wählt eine Spiel-URL, `controls=0` blendet Touch-Controls aus. Externe Dateien müssen direkt per HTTPS erreichbar sein und CORS erlauben. Die Besucher bestätigen den Start. Für Selbsthosting den vollständigen `docs/`-Ordner einschließlich `engine/` auf einen statischen Webserver kopieren. Browser-Audio, Gamepads und Performance variieren; externe CDNs können erforderlich sein. Keine sensiblen Anwendungsdaten auf derselben Origin hosten.

[Web-Player-README](https://github.com/ProfPlanloz/py16-web-player/blob/main/README.md) · [Sicherheit](DE-Sicherheit).
