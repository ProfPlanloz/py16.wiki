[Deutsch](DE-Studio) · [English](EN-Studio) · [Wiki / Home](Home)

# PY16 Studio: Einstieg und Export

[PY16 Studio](https://github.com/ProfPlanloz/py16_studio) ist ein separates Desktop-Werkzeug für Canvas, Sprite-Sheets, Tilesets, vier native Map-Layer, Objekte und Mode-7-Strecken. Laut README v1.9 benötigt es Python 3.10+.

## Starten

Unter Debian/Ubuntu im entpackten Studio-Ordner:

```bash
sudo apt install python3 python3-venv python3-tk
chmod +x start_linux.sh
./start_linux.sh
```

Unter Windows `start_windows.bat` verwenden; unter macOS Python mit Tk und eine virtuelle Umgebung verwenden. Die Erstinstallation benötigt Internet. OpenCV ist nur für Videos erforderlich.

## Arbeitsablauf

1. Grafiken im Canvas-/Sprite-Bereich erstellen, Tilesets vorbereiten und Tilemaps gestalten.
2. Im Layer Studio bis zu vier Kartenebenen organisieren. Objekte und Spawnpunkte im Object Studio platzieren; das sind Metadaten, keine automatisch erzeugte Spiellogik.
3. Native export verwenden und die Sprite-/Map-Budgets prüfen. Originalprojekte separat aufbewahren.
4. Für Mode 7 im Mode 7 Studio eine Bodentextur importieren, Oberflächen markieren, Startpunkte, Checkpoints und Wegpunkte setzen. Native validation ausführen.
5. Track als `.p16track` speichern oder `ground.p16tilemap`, `ground.p16tileset`, `ground.png` und `track.json` exportieren. Das Spiel muss Oberflächendaten und Rennlogik selbst verarbeiten. `track.json` wird nicht automatisch in die Cartridge integriert.

Die Studio-Winkelkonvention für Trackpunkte ist Grad im Uhrzeigersinn ab rechts; die Engine-API nutzt Radiant. Konvention beim Import prüfen. Studio ist kein zweiter Renderer. [Studio-README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md) · [Mode 7](DE-Mode7).

## Ausführliche Studio-Handbücher

- [Canvas, Sprites und Farben](DE-Studio-Grafik)
- [Tilesets, Tilemaps und Layer](DE-Studio-Level)
- [Objekte und Mode-7-Strecken](DE-Studio-Objekte-Strecken)
- [Nativer Export und Dateiformate](DE-Studio-Export)
