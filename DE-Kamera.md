[Deutsch](DE-Kamera) · [English](EN-Camera) · [Wiki / Home](Home)

# Kamera, Scrolling und Parallax

Weltkoordinaten bleiben unverändert, auch wenn der Bildausschnitt scrollt. Im normalen Vollbild gilt `screen_x = world_x - camera_x`. Eine 128×128 Map mit 8-Pixel-Tiles umfasst 1024×1024 Weltpixel. Der sichtbare Bereich ist 256×224.

```mermaid
flowchart LR
  W[Welt 1024 x 1024] --> K[Kamera Position]
  K --> V[Sicht 256 x 224]
  V --> H[HUD ohne Kamera]
```

Im Beispiel folgt die Kamera der Spielfigur, begrenzt auf 0–768. Nur sichtbare Tiles werden gezeichnet: 32 Spalten bei genau ausgerichteter Kamera, bis zu 33 bei Versatz. Die Hintergrundobjekte bewegen sich mit einem Viertel der Kamera-Geschwindigkeit, die Map mit voller Geschwindigkeit. Das ist Parallax, keine automatische Engine-Funktion.

## Zeichenreihenfolge

1. Kamera zurücksetzen, Hintergrund zeichnen.
2. Entfernte Ebenen mit kleinerem Offset zeichnen.
3. Hauptkamera setzen; sichtbare Map und Spielfigur zeichnen.
4. Vordergrund zeichnen, Kamera zurücksetzen, HUD zeichnen.

`draw_map()` erhält den Map-Ausschnitt in Tile-Koordinaten und die Zielposition in Weltpixeln. Ein HUD darf nicht versehentlich mit der Weltkamera gezeichnet werden. Für Splitscreen nutze stattdessen [Viewport-Koordinaten](DE-Multiplayer).

Test: Fahre an beide Weltgrenzen, beobachte gleichmäßige Bewegung und überprüfe, dass der Text stehen bleibt.

## Vollständiges Beispiel

Datei: [examples/wiki/parallax.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/parallax.py)

```python
import py16

x = 128
WORLD_W = 1024


def init():
    for j in range(8):
        for i in range(8):
            py16.sset(8+i, j, 3 if j < 2 else 4)
    for tx in range(128):
        for ty in range(22, 28):
            py16.mset(tx, ty, 1, layer=0)


def update():
    global x
    x += 2 * (int(py16.btn('right')) - int(py16.btn('left')))
    x = max(0, min(WORLD_W-8, x))


def draw():
    cam = max(0, min(WORLD_W-256, x-124))
    py16.camera()
    py16.cls(12)
    # Repeating scenery in screen coordinates, at one quarter camera speed.
    for i in range(4):
        px = i*96 - (cam//4 % 96)
        py16.rectfill(px, 96, 48, 80, 5)
    py16.camera(cam, 0)
    first = cam//8
    py16.draw_map(first, 0, first*8, 0, min(33, 128-first), 28, layer=0)
    py16.rectfill(x, 168, 8, 8, 8)
    py16.camera()
    py16.text('CAMERA: '+str(cam), 8, 8)


if __name__ == '__main__':
    py16.run(update, draw, init)
```

---

Quellcode: [graphics.py](https://github.com/ProfPlanloz/py16/blob/main/py16/graphics.py) · [maps.py](https://github.com/ProfPlanloz/py16/blob/main/py16/maps.py) · [splitscreen.py](https://github.com/ProfPlanloz/py16/blob/main/py16/splitscreen.py)
