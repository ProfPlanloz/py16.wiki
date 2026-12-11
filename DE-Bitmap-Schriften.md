[Deutsch](DE-Bitmap-Schriften) · [English](EN-Bitmap-Fonts) · [Wiki / Home](Home)

# Eigene Schriftarten und Textdarstellung

Die eingebaute `py16.text()`-Funktion verwendet eine 3×5-Pixel-Schrift, mit 4 Pixeln Zeichenabstand und 6 Pixeln Zeilenabstand in der geprüften Implementierung. Kleinschreibung wird visuell auf Großbuchstaben abgebildet. Für Titel und spezielle Zeichen kann man eigene Glyphen zeichnen.

Das Beispiel `bitmap_font.py` definiert 4×5-Muster als Zeichenketten. Eine `1` ergibt einen gefüllten Block; eine `0` bleibt transparent. `pixels()` erzeugt Rechtecke mit ganzzahliger Skalierung, ohne die Engine zu verändern. Der Zeichenabstand beträgt 5×Skalierung. Fehlende Zeichen verwenden `?`. Die Demo enthält bewusst nur P, Y, 1, 6, Leerzeichen und Fragezeichen; sie ist keine vollständige Schriftart.

## Übung

Ergänze A–Z, Ziffern und Umlaute. Definiere Zeilenumbrüche, Textbreite, Ausrichtung und gegebenenfalls variable Glyphenbreiten. Beschränke lange Strings und zeichne HUD-Text nach dem Zurücksetzen der Kamera. Bei fremden Fonts beachte die jeweilige Lizenz. Quelle: [graphics.py](https://github.com/ProfPlanloz/py16/blob/main/py16/graphics.py).

## Vollständiger Python-Code

Datei: [examples/wiki/bitmap_font.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/bitmap_font.py)

```python
"""Small custom bitmap font with integer scaling and fallback glyph."""

GLYPHS = {
    'P': ('1110', '1001', '1110', '1000', '1000'),
    'Y': ('1001', '1001', '0110', '0010', '0010'),
    '1': ('0110', '0010', '0010', '0010', '0111'),
    '6': ('0111', '1000', '1110', '1001', '0110'),
    ' ': ('0000',) * 5,
    '?': ('1110', '0001', '0110', '0000', '0100'),
}


def pixels(text, x, y, scale=1):
    if type(scale) is not int or not 1 <= scale <= 16:
        raise ValueError('scale 1..16')
    for i, ch in enumerate(text.upper()):
        for gy, row in enumerate(GLYPHS.get(ch, GLYPHS['?'])):
            for gx, v in enumerate(row):
                if v == '1':
                    yield x + (5 * i + gx) * scale, y + gy * scale, scale, scale


def main():
    import py16

    def draw():
        py16.cls(1)
        for x, y, w, h in pixels('PY16', 20, 80, 10):
            py16.rectfill(x, y, w, h, 10)
        py16.text('CUSTOM BITMAP FONT', 20, 150, 7)

    py16.run(lambda: None, draw)


if __name__ == '__main__':
    main()
```

Siehe auch: [API: Grafik](DE-API-Grafik) · [Lokalisierung und mehrsprachige Spiele](DE-Lokalisierung) · [Projektwerkstatt: Spiele und Grafik](DE-Projektwerkstatt)
