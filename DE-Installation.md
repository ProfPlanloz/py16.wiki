[Deutsch](DE-Installation) · [English](EN-Installation) · [Wiki / Home](Home)

# Installation

## Voraussetzungen

Python 3.9 oder neuer, pip und Pygame (mindestens 2.5). Eine grafische Desktop-Umgebung wird für die native Konsole benötigt.

## Installation

Empfohlen für alle optionalen Funktionen:

```bash
python -m pip install "py-16[all]"
```

Für die Grundfunktionen reicht `python -m pip install py-16`. Falls die Paketinstallation nicht verfügbar ist, installiere aus dem Quellcode:

```bash
git clone https://github.com/ProfPlanloz/py16.git
cd py16
python -m pip install ".[all]"
```

Unter Linux/macOS kann der Python-Befehl `python3` lauten. Verwende bei Bedarf eine virtuelle Umgebung (`python -m venv .venv`) und aktiviere diese vor der Installation.

## Starten

```bash
python -c "import py16; py16.run()"
```

Die Konsole startet in das BIOS bzw. lädt eine vorhandene `boot.p16` nach einem Countdown. Eine beliebige Taste kann den Countdown abbrechen.

## Optionale Pakete

| Zusatz | Funktion |
| --- | --- |
| `py-16[fast]` | NumPy-Beschleunigung |
| `py-16[pdf]` | PDF-Export |
| `py-16[covers]` | PDF-Cover-Vorschau |
| `py-16[recording]` | MP4-Aufnahmen |
| `py-16[all]` | Alle optionalen Abhängigkeiten |

Ohne lokale Installation kannst du kompatible Spiele im [Web Player](https://profplanloz.github.io/py16-web-player/) spielen.

Für Raspberry Pi und eigene Hardware siehe [Raspberry Pi und Einplatinencomputer](DE-Raspberry-Pi).

Weiter: [Spielen und Steuerung](DE-Spielen).
