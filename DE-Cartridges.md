[Deutsch](DE-Cartridges) · [English](EN-Cartridges) · [Wiki / Home](Home)

# Cartridges & PDF

## Cartridge-Formate

| Format | Bedeutung |
| --- | --- |
| `.p16` | Native Cartridge mit Code und Assets |
| `.pdf` | Lesbares Handbuch und eingebettete Cartridge |
| `.py` | Python-Quellcode für Entwicklung |
| `.p16archiv` | Separates Archivformat des PY16-Archivwerkzeugs |

Ein beliebiges PDF ist kein PY16-Spiel. Es muss eine passende Cartridge eingebettet sein. PDF-Cartridges sind keine Kopierschutz- oder Sandbox-Funktion.

## Speichern und Laden

- **F5:** Speichert `.p16` und bei installierten PDF-Abhängigkeiten auch `.pdf`.
- **F8:** Lädt die Cartridge; die PDF-Version wird bevorzugt, wenn sie vorhanden ist. Im Code-Editor kann man zunächst laden und prüfen, ohne den Code zu starten.
- **F9:** Startet bzw. lädt den Code neu. Erst nach Prüfung ausführen.
- **F7:** Öffnet den PDF-Editor für Cover, Titel, Autor, Gestaltung und Handbuchbilder.

## Eigenes PDF-Handbuch

Ergänze im Spielcode beispielsweise:

```python
# @manual
# @description
# Mein erstes Spiel.
# @controls
# Pfeiltasten: Bewegung
# @credits
# Autor: Dein Name
# @end
```

Mit `# @image 1` bindest du das erste im PDF-Editor hinterlegte Handbuchbild ein. `# @page` beginnt eine neue Seite. F5 exportiert die Cartridge mit dem Handbuch. Für den PDF-Export installiere `py-16[pdf]`.

Technische Details zum Dateiformat: [Cartridge-Spezifikation (.p16)](DE-Cartridge-Format).

Weiter: [Editoren](DE-Editoren).
