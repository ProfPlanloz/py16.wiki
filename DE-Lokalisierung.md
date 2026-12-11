[Deutsch](DE-Lokalisierung) · [English](EN-Localization) · [Wiki / Home](Home)

# Lokalisierung und mehrsprachige Spiele

Ein mehrsprachiges Spiel trennt Spielzustand und angezeigten Text. Nutze stabile IDs wie `points` statt übersetzter Texte als interne Schlüssel. Für diese Demo gibt es zwei Dictionaries, Deutsch und Englisch, mit englischem Fallback. Variablen werden mit `str.format` eingesetzt; die Übersetzungen enthalten dieselben Platzhalter.

## Checkliste

| Thema | Empfehlung |
| --- | --- |
| Texte | Kurze ASCII-kompatible Labels; Schrift-Glyphen tatsächlich testen |
| Parameter | Platzhalter-Namen in allen Sprachen beibehalten |
| Daten | Stabile IDs für Items, Levels, Menüs und Speicherstände |
| Layout | Längste Übersetzung bei 256×224 prüfen |
| Fallback | Unbekannte Sprache auf Englisch, unbekannter Schlüssel auf ID |

Das Beispiel `localized_game.py` wechselt mit X die Sprache und zählt mit Z. Der Punktestand bleibt beim Sprachwechsel unverändert. Beim Neustart wird Englisch gewählt; eine Speicherung der Sprache ist bewusst nicht enthalten. Für die Persistenz JSON mit validierter Sprachauswahl nutzen. Eigene Übersetzungsdateien als Daten behandeln, niemals als ausführbaren Code.

PY16 Studio besitzt ab 1.7 eigene Sprachpakete und benötigt einen Neustart für den Wechsel; das hier gezeigte Muster ist unabhängiger Spielcode und nicht das Studio-Format. Siehe [Studio](DE-Studio) und [Studio README](https://github.com/ProfPlanloz/py16_studio/blob/main/README.md).

## Vollständiges Beispiel: `localized_game.py`

Datei: [examples/wiki/localized_game.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/localized_game.py)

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

[Entwicklerwerkstatt](DE-Werkstatt)
