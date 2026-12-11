[Deutsch](DE-Quest-RPG) · [English](EN-Quest-RPG) · [Wiki / Home](Home)

# Projekt: Das Kräuter-Abenteuer

Ein vollständiges kleines Rollenspiel als Lernprojekt: Eine Figur sucht im Auftrag eines NPC ein Kraut und erhält fünf Münzen. Danach kann sie einen Trank beim Händler kaufen. Es gibt keine externen Grafiken, keine zufälligen Kämpfe und keine zusätzlichen Abhängigkeiten außer der PY16.

## Starten und spielen

Speichere das Beispiel als `quest_rpg.py` und starte `python quest_rpg.py` in deiner PY16-Umgebung. Pfeiltasten bewegen die Figur je Tastendruck um ein 8×8-Feld. Z spricht mit einem benachbarten NPC, kauft beim Händler oder benutzt abseits der NPCs einen Trank. G markiert den Auftraggeber, S den Händler.

1. Beginne neben G bei (4,5), drücke Z.
2. Gehe sieben Felder nach unten, 18 nach rechts durch die Maueröffnung und vier nach unten zum Kraut bei (22,16).
3. Kehre auf demselben Weg zurück und drücke Z. Die Belohnung wird nur einmal vergeben.
4. Gehe bis auf ein freies Nachbarfeld des Händlers (10,5), z. B. (9,5). Kaufe mit Z einen Trank für vier Münzen.
5. Entferne dich vom Händler und drücke Z, um einen Trank zu verbrauchen. Der Trank hat absichtlich noch keine Heilwirkung.

## Architektur

```mermaid
flowchart TD
  A[Eingabe] --> B[Game.move oder Game.interact]
  B --> C[Position Quest Inventar Muenzen]
  C --> D[draw]
  D --> E[PY16 Bildschirm]
```

Die Klasse `Game` enthält die Spiellogik, die Darstellung verwendet die öffentliche Grafik-API. Die Map ist hier ein logisches 32×24-Raster; sie wird nicht in die vier nativen Map-Layer geschrieben. Zustände: `new`, `active`, `done`. Der untere Bildschirmbereich ist für den HUD reserviert. [Dialoge](DE-Dialog-Quests) und [Handel](DE-Inventar-Handel) erläutern die Regeln. Für eine native Tilemap siehe [Layer-Rollenspiel](DE-Rollenspiel).

## Vollständiger Python-Code

Datei: [examples/wiki/quest_rpg.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/quest_rpg.py)

```python
"""Small complete quest RPG, native PY16. No external assets."""

from dataclasses import dataclass, field

W, H, TILE = 32, 24, 8
HERB, GUIDE, SHOP = (22, 16), (5, 5), (10, 5)


def blocked(x, y):
    return (
        not (1 <= x < W - 1 and 1 <= y < H - 1)
        or (x == 16 and y != 12)
        or (x, y) in (GUIDE, SHOP)
    )


def near(a, b):
    return abs(a[0] - b[0]) + abs(a[1] - b[1]) == 1


@dataclass
class Game:
    x: int = 4
    y: int = 5
    quest: str = 'new'
    coins: int = 3
    items: dict = field(default_factory=dict)
    message: str = 'Z: TALK / USE. ARROWS: MOVE'

    def move(self, dx, dy):
        x, y = self.x + dx, self.y + dy
        if not blocked(x, y):
            self.x, self.y = x, y
            if (x, y) == HERB and self.quest == 'active' and not self.items.get('herb'):
                self.items['herb'] = 1
                self.message = 'HERB FOUND! RETURN TO GUIDE.'

    def interact(self):
        pos = (self.x, self.y)
        if near(pos, GUIDE):
            if self.quest == 'new':
                self.quest = 'active'
                self.message = 'GUIDE: FIND THE HERB IN THE EAST.'
            elif self.quest == 'active' and self.items.get('herb') == 1:
                del self.items['herb']
                self.quest = 'done'
                self.coins += 5
                self.message = 'QUEST COMPLETE! +5 COINS'
            elif self.quest == 'active':
                self.message = 'GUIDE: CROSS THE GAP IN THE WALL.'
            else:
                self.message = 'GUIDE: THANK YOU, HERO!'
        elif near(pos, SHOP):
            if self.coins >= 4:
                self.coins -= 4
                self.items['potion'] = self.items.get('potion', 0) + 1
                self.message = 'BOUGHT POTION FOR 4 COINS.'
            else:
                self.message = 'SHOP: POTION COSTS 4 COINS.'
        elif self.items.get('potion', 0):
            self.items['potion'] -= 1
            self.message = 'POTION USED. DEMO ITEM EFFECT.'
        else:
            self.message = 'NOTHING TO USE HERE.'


def main():
    import py16

    g = Game()

    def update():
        for key, dx, dy in [
            ('left', -1, 0),
            ('right', 1, 0),
            ('up', 0, -1),
            ('down', 0, 1),
        ]:
            if py16.btnp(key):
                g.move(dx, dy)
                break
        if py16.btnp('z'):
            g.interact()

    def draw():
        py16.cls(3)
        for y in range(H):
            for x in range(W):
                if blocked(x, y):
                    py16.rectfill(x * TILE, y * TILE, TILE, TILE, 5)
        for pos, c, label in [(GUIDE, 12, 'G'), (SHOP, 10, 'S')]:
            x, y = pos
            py16.rectfill(x * 8, y * 8, 8, 8, c)
            py16.text(label, x * 8 + 2, y * 8 + 1, 0)
        if g.quest == 'active' and not g.items.get('herb'):
            py16.circfill(HERB[0] * 8 + 4, HERB[1] * 8 + 4, 3, 11)
        py16.rectfill(g.x * 8 + 1, g.y * 8 + 1, 6, 6, 7)
        py16.rectfill(0, 192, 256, 32, 1)
        py16.text(
            f'COINS {g.coins}  POTIONS {g.items.get("potion",0)}  {g.quest}', 4, 196, 7
        )
        py16.text(g.message, 4, 208, 7)

    py16.run(update, draw)


if __name__ == '__main__':
    main()
```
