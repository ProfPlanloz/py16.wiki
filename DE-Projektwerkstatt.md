[Deutsch](DE-Projektwerkstatt) · [English](EN-Project-Workshop) · [Wiki / Home](Home)

# Projektwerkstatt: Spiele und Grafik

Die Projektwerkstatt baut auf der [Entwicklerwerkstatt](DE-Werkstatt) auf. Sie enthält ein zusammenhängendes Rollenspiel, eigenständige Grafik-Experimente und ein eigenes Level-Dateiformat. Alle Beispiele kommen ohne externe Assets aus. Es handelt sich um Lehrbeispiele, nicht um Erweiterungen der Engine.

| Kapitel | Lernziel |
| --- | --- |
| [Das Kräuter-Abenteuer](DE-Quest-RPG) | Spiel mit Quest, Dialog, Inventar und Händler |
| [Dialoge und Quests](DE-Dialog-Quests) | Zustandsautomat |
| [Inventar und Handel](DE-Inventar-Handel) | Sichere Zustandsübergänge |
| [Eigener Level-Editor](DE-Level-Editor-Eigenbau) | Raster, Dateiformat und Validierung |
| [Fortgeschrittene Partikel](DE-Partikel-Fortgeschritten) | Emitter und Partikelbudget |
| [Wettereffekte](DE-Wettereffekte) | Tag/Nacht und Regen |
| [Raycasting](DE-Raycasting) | DDA und perspektivische Wände |
| [Bitmap-Schriften](DE-Bitmap-Schriften) | Eigene Glyphen |
| [Python-Lernplattform](DE-Python-Lernplattform) | Lernpfad |
| [Gesamtstichwortverzeichnis](DE-Gesamtindex) | Navigation durch alle Kapitel |

## Tests

Ob alle Beispiele in der Engine starten und laufen, prüft der Smoke-Test. Im Hauptrepo ausführen:

```bash
python tools/wiki_examples.py smoke examples/wiki
```

Die Spiellogik der Werkstatt-Beispiele prüfen zusätzlich die [Unit-Tests](DE-Cartridge-Tests). Ton, Export und Hardware testest du weiterhin von Hand.
