[Deutsch](DE-PY16OS-Fortgeschritten) · [English](EN-Advanced-PY16OS) · [Wiki / Home](Home)

# PY16OS-Anwendungsentwicklung für Fortgeschrittene

Die [Plugin-Grundlagen](DE-PY16OS-Plugins) führen `APP`, `init`, `update` und `draw` ein. Die folgenden Muster sind bewährte Praxis aus den App-Store-Apps, keine zusätzliche API des Betriebssystems.

## Fensterzustand

PY16OS erzeugt pro Plugin genau ein Fenster mit eigenem `win`-Dictionary. Lege veränderliche Listen, Dictionaries und Warteschlangen trotzdem in `init(win)` an, nicht als globale Objekte: So bleibt der Code testbar, und ein zweites Plugin aus derselben Vorlage teilt keinen Zustand. Globale Konstanten dürfen geteilt werden. Verwende eindeutige `APP["id"]`-Werte; die App-Store-ID muss nicht identisch sein. Optional sind `icon`, `min_w` und `min_h` (siehe [Plugin-Schnittstelle](DE-PY16OS-Plugins)).

| Callback | Verantwortung |
| --- | --- |
| `init(win)` | Anfangszustand, einmal beim Laden |
| `update(win, lx, ly, mp, msp, mh)` | Mausklicks im Fenster und Zustandsänderungen; läuft nur bei Mauseingaben |
| `draw(win, wx, wy, ww, wh, active)` | Ausgabe im Fenster; läuft jeden Frame und holt daher auch fertige Hintergrundresultate ab |

Lokale Koordinaten beziehen sich auf die linke obere Fensterecke; die ersten 14 Pixel sind die Titelleiste. `mp` steht für einen Linksklick (auch Z, Space oder Enter), `msp` für einen Rechtsklick (auch X), `mh` für die gehaltene linke Taste. PY16OS ruft `update` nur auf, wenn im Fenster geklickt oder die Taste gehalten wird; `draw` läuft jeden Frame. Alles, was ohne Klick weiterlaufen soll (Animationen, Ergebnisse aus Threads), gehört deshalb in `draw`.

## Daten und Lebenszyklus

- Schreibe Einstellungen bei einer konkreten Änderung, nicht bei jedem Frame. Nutze eine app-eigene Datei und sichere Benutzerdaten vor einem Formatwechsel.
- Speichere eine Schema-Version; prüfe Typ, Größe und Werte beim Laden. Bei defekten Dateien Fehler anzeigen, nicht stillschweigend überschreiben.
- Halte Dateizugriffe und Netzwerkanfragen aus `draw` heraus; dort nur fertige Ergebnisse abholen. Für lang laufende Aufgaben siehe [Netzwerk-Apps](DE-Netzwerk-Apps).
- Vermeide eigene Spielschleifen, `py16.run()` und globale Kameraänderungen in Plugins. Ein Plugin ist keine eigenständige Cartridge.
- `clip()` setzt den Clip auf den Viewport zurück, nicht auf den vorherigen Fenster-Clip. Prüfe deshalb, ob der OS-Renderer danach seinen eigenen Clip wieder setzt.

## Praktischer Ablauf

1. Verwende die [Zähler-App](DE-PY16OS-App) als Basis.
2. Ergänze einen Button und eine Zustandsvariable.
3. Prüfe das Verhalten bei Verschieben, Fokuswechsel, Überdeckung und Schließen. Es gibt keinen Close-Callback: Beim Schließen blendet PY16OS das Fenster nur aus, der Zustand in `win` bleibt erhalten.
4. Lege die Datei in den Ordner `apps/` und lade sie im Terminal mit `RELOAD` (siehe [Installieren](DE-PY16OS-App#installieren)).

Quellen: [Calendar](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/calendar_app/calendar_app.py), [Canvas256](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/canvas256_app/canvas256_app.py), [News](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/news_app/news_app.py).

---

[Entwicklerwerkstatt](DE-Werkstatt)
