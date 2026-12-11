[Deutsch](DE-UI-Dialoge) · [English](EN-UI-Dialogs) · [Wiki / Home](Home)

# Benutzeroberflächen, Fenster, Buttons und Dialoge

Eine gute Oberfläche für 256×224 Pixel braucht klare Zustände, kurze Beschriftungen und konsistente Hitboxen. Die Beispiele hier sind eigene Gestaltungsmuster, keine eingebauten Widgets der Konsole.

## Gemeinsame Geometrie

Die [Pixel-App](DE-Pixel-Werkzeug) definiert `UNDO`, `CLEAR`, `YES` und `NO` als `(x, y, w, h)`. Dieselben Rechtecke werden gezeichnet und für Mausklicks verwendet. Links/oben sind inklusive, rechts/unten exklusiv. Zeichne relativ zu `wx, wy`, prüfe Eingaben relativ zu `lx, ly`. Reserviere die 14 Pixel hohe Titelleiste gemäß der beobachteten App-Konvention.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Confirm: CLEAR
    Confirm --> Normal: NO / right click
    Confirm --> Normal: YES / clear and store undo
```

## Regeln für Dialoge

| Zustand | Verhalten |
| --- | --- |
| Normal | Buttons und Zeichenfläche reagieren |
| Bestätigung | Nur Dialogaktionen reagieren; übrige Eingaben werden verworfen |
| Beschäftigt | Neue Anfragen sperren, vorhandenes Ergebnis anzeigen |
| Fehler | Kurzer Hinweis und bewusste Wiederholung |

Zeichne den Dialog zuletzt. Gib ihm eigene Rechtecke und verlasse `update` nach der Modalbehandlung. Bei Fehlern keine Benutzerdatei löschen. `draw` darf keine Zustandsänderung auslösen, auch wenn mehrfach gezeichnet wird. Für eine größere Oberfläche teste Mindestfenstergröße und Clipping bei Verschiebung. Die 3×5-Schrift benötigt ungefähr vier Pixel pro Zeichen; teste breite Texte und beschränke dich auf unterstützte Glyphen.

## Testmatrix

- Klick in einer Ecke, unmittelbar außerhalb und an der gemeinsamen Button-Grenze.
- Fenster verschieben; derselbe lokale Klick muss dieselbe Wirkung haben.
- Dialog abbrechen; ursprünglicher Zustand bleibt erhalten.
- Bei Fokusverlust und Schließen auf der echten OS-Version prüfen, dass kein aktiver Strich oder Dialog hängen bleibt.

Beispiele der echten Apps: [Calendar-Modal](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py) und [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py).

---

[Entwicklerwerkstatt](DE-Werkstatt)
