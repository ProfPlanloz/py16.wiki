[Deutsch](DE-Best-Practices) · [English](EN-Best-Practices) · [Wiki / Home](Home)

# Best Practices und Programmierkonventionen

Diese Empfehlungen gelten für eigene PY16-Spiele und Plugins, nicht als verbindlicher Standard des Projekts.

## Organisation

Für kleine Spiele reicht eine Datei. Wenn die Logik wächst, trenne Eingabe, Spiellogik, Zeichnen und Datenhaltung. Vermeide zirkuläre Imports; rufe `py16.run` nur im Starter auf. Modulare Spiele müssen gegebenenfalls mit [PY16 Archiv](DE-Archiv) für die Weitergabe vorbereitet werden; externe Dateien sind nicht automatisch in einer PDF-Cartridge enthalten.

| Bereich | Konvention |
| --- | --- |
| Namen | `snake_case` für Funktionen und Variablen, `UPPER_CASE` für Konstanten |
| Koordinaten | Tile-, Welt-, Bildschirm- und Fensterkoordinaten benennen und nicht mischen |
| Zeit | Einheiten im Namen oder Kommentar (`frames`, `ms`, `seconds`) |
| Spielzustand | `init` setzt alles für einen neuen Start zurück |
| Eingabe | `btn` für gehaltene Bewegung, `btnp` für einmalige Aktionen |
| Grafik | Kamera und Blend-Modus bewusst zurücksetzen; UI separat zeichnen |
| Daten | Versionsfeld, Typ-/Werteprüfung und nachvollziehbare Fehler |
| Sprache | Stabile IDs und separate Übersetzungen |
| Sicherheit | Nur vertrauenswürdige Cartridges, keine Secrets in Code oder PDF |

## Beispiel-Projektstruktur

```text
my_game/
  main.py
  game.py
  assets/
  tests/
  README.md
  LICENSE
```

Diese Struktur ist ein Vorschlag. Ein `.p16`-Export übernimmt nicht automatisch alle Dateien. Prüfe bei Veröffentlichung die tatsächliche Verpackung. Verwende keine absoluten lokalen Pfade für mitgelieferte Assets; teste den Start aus einem anderen Arbeitsverzeichnis. Für ein unabhängiges Lernspiel sind reine Logikfunktionen besonders nützlich, weil sie ohne Pygame getestet werden können.

## Vor einem Release

1. Version und getestete Engine-Version notieren, Lizenz und Autoren der Assets prüfen.
2. Neue Beispiele und Screenshots aus tatsächlicher Laufzeit erstellen; schematische Darstellungen als solche kennzeichnen.
3. Alle [Tests](DE-Cartridge-Tests) und die [Veröffentlichungscheckliste](DE-Veroeffentlichung) durchführen.
4. Handbuch und Steuerung in beiden Sprachen pflegen; alte Spielstände sichern und Migrationen erklären.

---

[Entwicklerwerkstatt](DE-Werkstatt)
