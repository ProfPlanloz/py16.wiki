[Deutsch](DE-Werkstatt) · [English](EN-Workshop) · [Wiki / Home](Home)

# Entwicklerwerkstatt: Spiele und Anwendungen

Dieser Lernpfad baut auf [Fortgeschrittener Entwicklung](DE-Entwicklung) und dem [technischen Referenzhandbuch](DE-Technik) auf. Alle Programme und Tests liegen auch als Dateien im Ordner [`examples/wiki`](https://github.com/ProfPlanloz/py16/tree/main/examples/wiki) des Hauptrepos. Die Plugin-Beispiele installierst du wie jede [PY16OS-App](DE-PY16OS-App).

| Thema | Ziel |
| --- | --- |
| [PY16OS-Anwendungsentwicklung für Fortgeschrittene](DE-PY16OS-Fortgeschritten) | App-Zustand und Lebenszyklus |
| [Ein eigenes Pixel-Grafikwerkzeug entwickeln](DE-Pixel-Werkzeug) | Pixelraster, Undo und Pipette |
| [Benutzeroberflächen, Fenster, Buttons und Dialoge](DE-UI-Dialoge) | Konsistente Hitboxen und modale Dialoge |
| [Netzwerkfunktionen und Online-Anwendungen](DE-Netzwerk-Apps) | HTTPS-Worker, Queue und Fehlerfälle |
| [Prozedurale Welten und Kartengenerierung](DE-Prozedurale-Welten) | Deterministische, erreichbare Labyrinthe |
| [Fortgeschrittene Spielphysik](DE-Spielphysik) | Schwerkraft, Rückprall und Teilbewegungen |
| [Spiele mit künstlicher Intelligenz: Minimax](DE-Minimax-KI) | Lokale strategische KI |
| [Lokalisierung und mehrsprachige Spiele](DE-Lokalisierung) | Sprachumschaltung und Fallback |
| [Testverfahren für eigene Cartridges](DE-Cartridge-Tests) | Neun reproduzierbare Tests |
| [Best Practices und Programmierkonventionen](DE-Best-Practices) | Struktur und Release-Checkliste |

Die Spielprogramme lassen sich einzeln mit `python dateiname.py` starten. Die Plugin-Beispiele (`wiki_pixel_app.py`, `wiki_network_app.py`) haben keine eigene Spielschleife. Das Testmodul `test_wiki_examples.py` startet keine Konsole und baut keine Netzwerkverbindung auf.

Weiter mit Stufe 5: [Projektwerkstatt: Spiele und Grafik](DE-Projektwerkstatt).
