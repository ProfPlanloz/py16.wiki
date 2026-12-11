[Deutsch](DE-Quest-RPG) · [English](EN-Quest-RPG) · [Wiki / Home](Home)

# Project: The Herb Adventure

A complete small educational RPG: a character collects an herb for an NPC and receives five coins. The character can then buy a potion from a merchant. No external graphics, random combat or dependencies beyond PY16 are required.

## Run and play

Save the example as `quest_rpg.py` and run `python quest_rpg.py` in your PY16 environment. Arrow keys move one 8×8 cell per press. Z talks to an adjacent NPC, buys at the shop, or uses a potion away from NPCs. G marks the guide and S the shopkeeper.

1. Start beside G at (4,5) and press Z.
2. Move seven cells down, 18 right through the wall opening and four down to the herb at (22,16).
3. Return along the same route and press Z. The reward is granted only once.
4. Approach a free adjacent cell of the merchant (10,5), such as (9,5). Press Z to buy a potion for four coins.
5. Move away and press Z to consume a potion. The potion deliberately has no healing effect yet.

## Architecture

```mermaid
flowchart TD
  A[Input] --> B[Game.move or Game.interact]
  B --> C[Position quest inventory coins]
  C --> D[draw]
  D --> E[PY16 screen]
```

`Game` contains game logic; rendering uses the public graphics API. The map is a logical 32×24 grid, not stored in the four native map layers. States: `new`, `active`, `done`. The bottom screen area is reserved for the HUD. [Dialogue](EN-Dialogue-Quests) and [Trading](EN-Inventory-Trade) explain the rules. For native tilemaps see the [layered RPG](EN-RPG).

## Complete Python code

File: [examples/wiki/quest_rpg.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/quest_rpg.py)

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
