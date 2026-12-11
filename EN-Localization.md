[Deutsch](DE-Lokalisierung) · [English](EN-Localization) · [Wiki / Home](Home)

# Localization and multilingual games

A multilingual game separates game state from displayed text. Use stable IDs such as `points` rather than translations as internal keys. This demo uses German and English dictionaries with English fallback. Variables are substituted using `str.format`; translations use identical placeholders.

## Checklist

| Topic | Recommendation |
| --- | --- |
| Text | Short ASCII-compatible labels; test actual font glyphs |
| Parameters | Keep placeholder names in every language |
| Data | Stable item, level, menu and save IDs |
| Layout | Check the longest translation at 256×224 |
| Fallback | Unknown language falls back to English; unknown key to its ID |

In `localized_game.py`, X changes language and Z increments the score. The score remains unchanged when switching language. Restart selects English; persistence is deliberately omitted. To persist, use JSON with a validated language choice. Treat custom translation files as data, never executable code.

Since version 1.7, PY16 Studio has its own language packs and requires a restart to change language; this is independent game code, not the Studio format. See [Studio](EN-Studio) and [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md).

## Complete example: `localized_game.py`

File: [examples/wiki/localized_game.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/localized_game.py)

```python
"""Stable message IDs and ASCII labels for PY16's tiny font."""
MESSAGES = {
    'en': {'title': 'LANGUAGE LAB', 'points': 'SCORE: {n}',
           'hint': 'Z: POINT  X: LANGUAGE'},
    'de': {'title': 'SPRACHLABOR', 'points': 'PUNKTE: {n}',
           'hint': 'Z: PUNKT  X: SPRACHE'},
}


def tr(lang, key, **values):
    template = MESSAGES.get(lang, {}).get(key, MESSAGES['en'].get(key, key))
    return template.format(**values)


lang, score = 'en', 0


def init():
    global lang, score
    lang, score = 'en', 0


def update():
    import py16
    global lang, score
    if py16.btnp('x'):
        lang = 'de' if lang == 'en' else 'en'
    if py16.btnp('z'):
        score += 1


def draw():
    import py16
    py16.cls(1)
    py16.text(tr(lang, 'title'), 8, 12, 7)
    py16.text(tr(lang, 'points', n=score), 8, 32, 10)
    py16.text(tr(lang, 'hint'), 8, 52, 7)


if __name__ == '__main__':
    import py16
    py16.run(update, draw, init)
```

---

[Developer workshop](EN-Workshop)
