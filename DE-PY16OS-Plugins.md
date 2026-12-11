[Deutsch](DE-PY16OS-Plugins) · [English](EN-PY16OS-Plugins) · [Wiki / Home](Home)

# PY16OS: Plugin-Schnittstelle

Die Schnittstelle ist im Plugin-Loader von PY16OS definiert ([`py16os.py`](https://github.com/ProfPlanloz/py16/blob/main/py16os.py), Abschnitt PLUGIN-SYSTEM; derselbe Code steckt in der App-Store-Cartridge). Jede `.py`-Datei im Ordner `apps/` ist eine App.

| Element | Funktion |
| --- | --- |
| `APP` | Pflicht. Dictionary mit `id` (Pflicht, eindeutig), `name` (wird großgeschrieben, max. 10 Zeichen), `w`, `h` (Standard 140 × 110), `resizable`, `min_w`, `min_h` (Standard 60 × 50) und optional `icon` |
| `init(win)` | Optional. Wird einmal beim Laden mit dem Fenster-Dictionary aufgerufen |
| `update(win, lx, ly, mp, msp, mh)` | Pflicht. Läuft nur bei Mauseingaben im Fenster. `lx`, `ly`: Position relativ zur linken oberen Fensterecke; `mp`: Linksklick (auch Z, Space, Enter); `msp`: Rechtsklick (auch X); `mh`: linke Taste gehalten |
| `draw(win, wx, wy, ww, wh, active)` | Pflicht. Läuft jeden Frame, solange das Fenster sichtbar und nicht minimiert ist; absolute Fensterkoordinaten, Breite, Höhe, Aktivzustand |

Die Apps im App Store lassen die ersten 14 Pixel der Fensterhöhe für die Titelleiste frei. Der Inhalt beginnt bei `wy + 14`; Eingabe-Hitboxen verwenden denselben lokalen Offset. `py16.clip(wx, wy + 14, ww, wh - 14)` begrenzt die Ausgabe (bei normaler Vollbild-Kamera); Clip danach zurücksetzen. Keine eigene `py16.run()`-Schleife in der App. Speichere Zustand pro Fenster in `win`, nicht in globalen Variablen, und beachte dynamische Fenstergrößen. Keine Annahme über eindeutige Arbeitsverzeichnisse: bestehende Apps nutzen relative Pfade.

## Laden, Fehler und Icons

- PY16OS lädt `apps/*.py` beim Start. Im Terminal (CMD) lädt `RELOAD` neue Dateien nach, `APPS` listet die geladenen Plugins.
- Fehlt `APP` oder `APP["id"]`, ist die ID schon vergeben oder fehlt `update` bzw. `draw`, wird die Datei übersprungen; `RELOAD` zeigt den Grund an.
- Ausnahmen fängt PY16OS ab. Bei einem Fehler in `draw` zeigt das Fenster PLUGIN ERROR und den Anfang der Meldung; Fehler in `update` und `init` werden stillschweigend ignoriert.
- Pro Plugin gibt es genau ein Fenster. Schließen blendet es nur aus; es gibt keinen Close-Callback, der Zustand in `win` bleibt erhalten.
- Icon: zuerst `APP["icon"]` (Pfad relativ zu `apps/`), sonst `apps/<dateiname>.p16img`, sonst `apps/<id>.p16img`. Beim ersten Laden legt PY16OS das Icon auf den Desktop; danach per Rechtsklick und ADD.

Einige Apps importieren `tr` aus `__main__` mit einem Fallback; dies ist keine garantierte Übersetzungs-API. Fehlende OS-Funktionen nicht erfinden. [Erste App](DE-PY16OS-App) · [Für Fortgeschrittene](DE-PY16OS-Fortgeschritten) · [Sicherheit](DE-Sicherheit).

Quellen: [py16os.py](https://github.com/ProfPlanloz/py16/blob/main/py16os.py) · Beispiel-Apps: [Calendar](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py) · [B-IMG](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py) · [Sheets](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/sheets_app/sheets_app.py).
