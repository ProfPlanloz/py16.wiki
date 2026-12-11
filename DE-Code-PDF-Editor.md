[Deutsch](DE-Code-PDF-Editor) · [English](EN-Code-PDF-Editor) · [Wiki / Home](Home)

# Code- und PDF-Editor

## F6 – Code

Bearbeite die Python-Callbacks `init`, `update`, `draw`. Ctrl+C/X/V bearbeitet die Zwischenablage, Ctrl+Z/Y macht Änderungen rückgängig oder wiederholt sie, Ctrl+F sucht, Tab/Shift+Tab rückt ein oder aus. Ctrl+S schreibt in die externe Python-Datei; F9 lädt Code neu. Bei fremden Cartridges zuerst F6 öffnen und F8 zum Laden ohne Ausführung verwenden; prüfe den Code vor F9. Das ist keine Sandbox.

## F7 – PDF

| Tab | Zweck |
| --- | --- |
| META | Titel, Autor, Cover-Typ (Sheet/Map/Screenshot/Custom) |
| STYLE | Farben und Schriftfamilie, Schriftgröße, fett/kursiv/unterstrichen |
| IMAGE | Eigenes PNG/JPG als Cover (max. 200 KB) |
| MANUAL | Bis zu 16 Handbuchbilder mit Beschriftungen |

Tab/Shift+Tab wechselt den Bereich; Pfeile wählen Felder oder Werte, Space schaltet boolesche Optionen. Ctrl+V fügt Text ein. Enter lädt ein Bild aus dem Pfadfeld. Drag & Drop auf IMAGE setzt das Cover, auf anderen Tabs ein Handbuchbild. Ctrl+G im MANUAL-Tab fügt den beim Öffnen eingefrorenen Spielframe hinzu. Pfeile links/rechts sortieren Bilder; Del löscht das gewählte Bild. Ctrl+S speichert `.p16` und `.pdf`.

## Handbuch aus Code

```python
# @manual
# @description
# Sammle alle Sterne!
# @image level.png
# @controls
# Arrows : Move
# @credits
# Author: Me
# @end
```

`# @page` erzeugt einen Seitenumbruch; `# @image 2 50%` platziert Bild 2 mit halber Seitenbreite. Namen sind robuster als Nummern, wenn Bilder umsortiert werden. Nicht platzierte Bilder erscheinen am Ende. PDF-Export benötigt die optionalen PDF-Abhängigkeiten.

[Cartridges](DE-Cartridges) · [Sicherheit](DE-Sicherheit)

---

Quellcode: [code_editor.py](https://github.com/ProfPlanloz/py16/blob/main/py16/code_editor.py) · [editor_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/editor_pdf.py)
