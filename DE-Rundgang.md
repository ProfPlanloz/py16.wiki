[Deutsch](DE-Rundgang) · [English](EN-Visual-Tour) · [Wiki / Home](Home)

# Visueller Rundgang

## So sieht die PY16 aus

![Gameplay aus dem Hauptrepository](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf4.gif)

![Zweites Gameplay-Beispiel](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf5.gif)

Die Bilder stammen aus der [Projekt-README](https://github.com/ProfPlanloz/py16/blob/main/README.md). Sie zeigen Gameplay, keine Editor-Screenshots. Die folgende Übersicht ist ein schematischer Ablauf, keine Abbildung der tatsächlichen Bedienoberfläche.

```mermaid
flowchart TD
  B[BIOS] -->|Enter| G[Spiel]
  B -->|F6| C[Code-Editor]
  G -->|F1 / F2| A[Sprites und Maps]
  G -->|F3 / F4 / F10| S[Sound Musik Samples]
  G -->|F6| C
  C -->|F9| G
  G -->|F7| P[PDF-Editor]
  G -->|F5| F[Cartridge speichern]
  G -->|F12| B
```

## Erster Rundgang

1. Starte die Konsole und wähle im BIOS ein vertrauenswürdiges Spiel.
2. Öffne F1 und wähle eine Sprite-ID. Malen links, Löschen rechts; Pfeiltasten wechseln die ID.
3. Öffne F2 und wähle eine Ebene mit 1–4. Linksklick setzt ein Tile; Rechtsklick löscht es.
4. F3/F4 öffnen Tracker-Editoren; F10 öffnet Samples. F6 führt zum Code, F9 lädt ihn neu.
5. F7 bereitet das PDF vor; F5 speichert. F11 wechselt den Vollbildmodus, F12 führt zum BIOS zurück.

Arbeite mit einer Testkopie. Die Editoren verändern die laufenden Cartridge-Daten. Siehe [Editor-Handbuch](DE-Editoren).

Mit Ctrl+R kannst du eine Gameplay-Aufnahme starten und stoppen; die Dateien landen unter `~/.py16/recordings/`.

---

Quellcode: [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [editors.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editors.py)
