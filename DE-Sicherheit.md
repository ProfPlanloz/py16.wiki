[Deutsch](DE-Sicherheit) · [English](EN-Safety) · [Wiki / Home](Home)

# Sicherheit & Hilfe

## Sicherheit

> **Wichtig:** Die native PY16-Konsole führt Cartridge-Code als regulären Python-Code aus. Es gibt keine Sandbox.

Cartridges können mit den Rechten des ausführenden Benutzers Dateien lesen, verändern oder löschen, Netzwerkverbindungen herstellen und auf verfügbare Geräte zugreifen. Das gilt auch für PDF-Cartridges. Der Web Player ist ebenfalls keine dedizierte Sicherheits-Sandbox.

- Führe nur vertrauenswürdige Cartridges und Apps aus.
- Prüfe unbekannten Code vor der Ausführung; F6 öffnet den Code-Editor, F8 lädt dort ohne direkte Ausführung, F9 führt den Code aus. Achte auch auf importierte Module und eingebettete Inhalte.
- Starte PY16 nicht mit Administrator- oder Root-Rechten.
- Sichere wichtige Dateien und eigene Projekte regelmäßig.

## Häufige Fragen

| Problem | Lösungsvorschlag |
| --- | --- |
| Python meldet `ModuleNotFoundError: py16` | Installiere `py-16` in derselben Python-Umgebung, mit der du startest. |
| Kein PDF-Export | Installiere `py-16[pdf]`. |
| Ein Spiel erscheint nicht im BIOS | Prüfe Dateiformat und Cartridge-Verzeichnis. |
| Ein Spiel funktioniert im Browser nicht | Versuche die native Konsole; nicht jede Cartridge ist browserkompatibel. |
| Spiel hängt oder Editor ist geöffnet | Versuche F12, um zum BIOS zurückzukehren. Bei einem blockierten Prozess ggf. das Fenster schließen. |

## Fehler melden

Öffne ein [GitHub Issue](https://github.com/ProfPlanloz/py16/issues) mit Betriebssystem, Python-Version, PY16-Version, Schritten zur Reproduktion und Fehlermeldung. Entferne persönliche Daten aus Logs.

Die Hauptkonsole ist GPLv3-lizenziert. Für Spiele und Assets gelten ihre jeweiligen Lizenzen.

Siehe auch: [Cartridges ohne Ausführung untersuchen](DE-Cartridge-Pruefung) · [Performance und Debugging](DE-Debugging) · [Installation](DE-Installation)
