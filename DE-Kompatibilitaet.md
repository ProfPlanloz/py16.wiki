[Deutsch](DE-Kompatibilitaet) · [English](EN-Compatibility) · [Wiki / Home](Home)

# Kompatibilitätsmatrix

Die Tabelle beschreibt dokumentierte Fähigkeiten, nicht praktisch zertifizierte Kombinationen. Stand: Konsolen-Paket 1.2, Studio-README 1.9, Archiv-README 2.2.0, PY16OS laut App-Store-Index 1.1. Die Komponenten haben unabhängige Versionsnummern.

| Eingabe / Aufgabe | Native PY16 | Studio | Web Player | Archiv / PY16OS |
| --- | --- | --- | --- | --- |
| `.p16` / spielbare PDF | Laden und spielen | Neue native Vorschau `.p16` | Kompatible Carts, keine Garantie | Archiv kann native Launcher erzeugen |
| Python-Spiel mit externen Modulen | Host-Abhängigkeiten beachten | Keine vollständige Spiellogik | Oft nicht geeignet | Archiv SFX für modulare Projekte |
| Studio-Sheet, Tileset, Map | Nach Atlas-Export | Bearbeiten | Nach Export und Test | Nicht direkt spielbar |
| Object-/Track-JSON | Spielcode wertet aus | Erzeugen | Spielcode und Browser prüfen | Separate Dateien mitliefern |
| `.p16archiv` | SFX-Launcher nötig | Kein direkter Export | Nicht voraussetzen | Archiv packt/entpackt |
| PY16OS-App `.py` | OS als Cartridge erforderlich | Kein OS-Plugin-Editor | Nicht voraussetzen | PY16OS Plugin-Konvention |
| `.p16img`/`.p16canvas`/`.p16mov` | Formatabhängiger Code nötig | Canvas/Sprite-Formate prüfen | Nicht direkt spielbar | Passende PY16OS-App |

## Testmatrix vor Veröffentlichung

Native Ausführung, F5/F8-Roundtrip, PDF-Anhang, externe Dateien, Gamepad, Audio, Windows/Linux/macOS nach Zielplattform, Web Player separat. Studio benötigt laut README Python 3.10+, Archiv laut README Python 3.9+ mit Tkinter; native PY16 laut Paketkonfiguration Python 3.9+. Version und Git-Commit der tatsächlich getesteten Komponenten notieren. Nicht getestete Plattformen als solche kennzeichnen.

[Dateiformate](DE-Asset-Formate) · [Veröffentlichung](DE-Veroeffentlichung) · [Ökosystem](DE-Oekosystem).
