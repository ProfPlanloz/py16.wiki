[Deutsch](DE-Inventar-Handel) · [English](EN-Inventory-Trade) · [Wiki / Home](Home)

# Inventory, items and trading

The [RPG example](EN-Quest-RPG) stores items in a dictionary such as `{'herb': 1, 'potion': 2}`. IDs are independent of displayed language. `field(default_factory=dict)` gives each character its own inventory.

## Transactions

| Operation | Precondition | Change |
| --- | --- | --- |
| Collect herb | Quest active, on herb cell, not held | `herb = 1` |
| Finish quest | Quest active, herb held | Remove herb, +5 coins |
| Buy potion | Beside shop, at least 4 coins | −4 coins, +1 potion |
| Use potion | Away from NPC, potion count > 0 | −1 potion |

Check all preconditions before changing values. Failed purchases change neither coins nor inventory. Potions only demonstrate consumption; health and healing are extension exercises. The example has no selling dialog or persistent storage.

## Extend it

Create an item catalog with price, localized name and effect. Limit stack sizes, validate nonnegative integers when loading, and store data rather than executable expressions. Use [Game state and saving](EN-Game-State) as a complementary pattern (a separate project). Test exactly four coins, insufficient coins and repeated quest completion.
