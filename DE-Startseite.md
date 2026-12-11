[Deutsch](DE-Startseite) · [English](EN-Home) · [Wiki / Home](Home)

# Startseite

PY16 ist eine Fantasy-Konsole in Python und Pygame, inspiriert von der 16-Bit-Ära. Sie verbindet eine Spielumgebung mit eingebauten Werkzeugen für Grafik, Sound, Musik und Programmierung. Spiele können als native Cartridges oder als spielbare PDF-Dateien mit Handbuch verteilt werden.

## Wo möchtest du anfangen?

| Ich möchte … | Hier geht's los |
| --- | --- |
| Spiele spielen | [Installation](DE-Installation) → [Spielen & Steuerung](DE-Spielen), oder ohne Installation im [Web Player](https://profplanloz.github.io/py16-web-player/) |
| Python lernen | [PY16 als Python-Lernplattform](DE-Python-Lernplattform): Lernpfad ohne Vorkenntnisse in Spieleentwicklung |
| Ein eigenes Spiel bauen | [Dein erstes Spiel](DE-Erstes-Spiel) → [Lernpfad mit sechs Spielen](DE-Tutorials) |
| Etwas nachschlagen | [API-Referenz](DE-API) · [API-Index](DE-API-Index) · [Glossar](DE-Glossar) · [Gesamtindex](DE-Gesamtindex) |

## Technische Daten

| Eigenschaft | Spezifikation |
| --- | --- |
| Bildschirm | 256 × 224 Pixel, 60 FPS |
| Palette | 256 Farb-Indizes; keine dauerhaft gespeicherte freie RGB-Palette |
| Sprite-Sheet | 256 × 256 Pixel, 1024 Sprites à 8 × 8 |
| Sprite-Größe | 8 × 8 bis 64 × 64 Pixel |
| Map | 4 Layer à 128 × 128 Tiles |
| Sound | 8 Kanäle, 4 Wellenformen, ADSR, PWM |
| Samples | 16 Slots für WAV/OGG |
| Sprache | Python |
| Cartridge | `.p16` oder `.pdf` mit eingebetteter Cartridge |

Weitere Funktionen: mehrere Map-Layer, Mode 7, Splitscreen, Gamepad-Unterstützung, Partikel, Scanline-Effekte und Bildschirmaufnahmen.

## Lernpfad in fünf Stufen

| Stufe | Seite | Inhalt |
| --- | --- | --- |
| 1 | [Dein erstes Spiel](DE-Erstes-Spiel) | Spielschleife, Eingabe, Zeichnen |
| 2 | [Sechs Spiele](DE-Tutorials) | Pong, Space Shooter, Jump-and-Run, Rollenspiel, Speicherstand, Mode-7-Rennen |
| 3 | [Fortgeschrittene Entwicklung](DE-Entwicklung) | Animation, Kamera, KI, Mode 7, Sound, Veröffentlichung |
| 4 | [Entwicklerwerkstatt](DE-Werkstatt) | Physik, Minimax-KI, Lokalisierung, PY16OS-Apps, Tests |
| 5 | [Projektwerkstatt](DE-Projektwerkstatt) | Kräuter-Abenteuer, Raycasting, Level-Editor, Wetter, Schriften |

Alle Code-Beispiele gibt es auch als Dateien im Ordner [`examples/wiki`](https://github.com/ProfPlanloz/py16/tree/main/examples/wiki) des Hauptrepos.

## Themen

- **Grafik und Effekte:** [Sprite-Speicher und Atlas](DE-Sprite-Speicher) · [Sprite-Animation](DE-Animation) · [Kamera, Scrolling und Parallax](DE-Kamera) · [Tutorial: Partikel und Scanlines](DE-Grafikeffekte) · [Fortgeschrittenes Partikelsystem](DE-Partikel-Fortgeschritten) · [Tag-Nacht-Wechsel und Wettereffekte](DE-Wettereffekte) · [Tutorial: Mode 7](DE-Mode7) · [Mode 7 – fortgeschritten](DE-Mode7-Fortgeschritten) · [Pseudo-3D mit Raycasting](DE-Raycasting) · [Eigene Schriftarten und Textdarstellung](DE-Bitmap-Schriften)
- **Spiellogik:** [Fortgeschrittene Spielphysik](DE-Spielphysik) · [Gegner-KI und Wegfindung](DE-KI) · [Spiele mit künstlicher Intelligenz: Minimax](DE-Minimax-KI) · [Dialoge und Quest-Systeme](DE-Dialog-Quests) · [Inventar, Gegenstände und Handel](DE-Inventar-Handel) · [Prozedurale Welten und Kartengenerierung](DE-Prozedurale-Welten) · [Tutorial: Lokaler Multiplayer](DE-Multiplayer) · [Lokalisierung und mehrsprachige Spiele](DE-Lokalisierung)
- **Sound:** [Sounddesign und Musikproduktion](DE-Sounddesign) · [Sound, Musik und Sample-Editor](DE-Audio-Editoren)
- **Editoren und Werkzeuge:** [Sprite- und Map-Editor](DE-Sprite-Map-Editor) · [Code- und PDF-Editor](DE-Code-PDF-Editor) · [Einen eigenen Level-Editor bauen](DE-Level-Editor-Eigenbau) · [Ein eigenes Pixel-Grafikwerkzeug entwickeln](DE-Pixel-Werkzeug) · [Benutzeroberflächen, Fenster, Buttons und Dialoge](DE-UI-Dialoge)
- **Testen und veröffentlichen:** [Performance und Debugging](DE-Debugging) · [Best Practices und Programmierkonventionen](DE-Best-Practices) · [Testverfahren für eigene Cartridges](DE-Cartridge-Tests) · [Cartridges ohne Ausführung untersuchen](DE-Cartridge-Pruefung) · [Spiele veröffentlichen und verteilen](DE-Veroeffentlichung)
- **Ökosystem:** [PY16-Ökosystem](DE-Oekosystem) · [PY16 Studio](DE-Studio) · [PY16 Archiv](DE-Archiv) · [Web Player](DE-Web-Player)
- **PY16OS:** [PY16OS und App Store](DE-PY16OS) · [PY16OS – Anwenderhandbuch](DE-PY16OS-Handbuch) · [Eine eigene PY16OS-App schreiben](DE-PY16OS-App) · [PY16OS: Plugin-Schnittstelle](DE-PY16OS-Plugins) · [PY16OS-Anwendungsentwicklung für Fortgeschrittene](DE-PY16OS-Fortgeschritten) · [Netzwerkfunktionen und Online-Anwendungen](DE-Netzwerk-Apps)
- **Hardware:** [Raspberry Pi und Einplatinencomputer](DE-Raspberry-Pi) · [Eine eigene PY16-Hardware-Konsole bauen](DE-Hardware-Konsole) · [Kompatibilitätsmatrix](DE-Kompatibilitaet)
- **Referenz:** [API-Referenz](DE-API) · [API-Index](DE-API-Index) · [Technisches Referenzhandbuch](DE-Technik) (Dateiformate, Kompatibilität) · [Engine-Architektur](DE-Architektur) · [Glossar](DE-Glossar) · [Gesamtindex](DE-Gesamtindex)

![Gameplay](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf5.gif)

Die Hauptkonsole steht unter GPLv3. Einzelne Spiele und Assets können andere Lizenzen haben. Cartridges enthalten ausführbaren Python-Code: [Sicherheit & Hilfe](DE-Sicherheit).
