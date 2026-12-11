[Deutsch](DE-Dialog-Quests) · [English](EN-Dialogue-Quests) · [Wiki / Home](Home)

# Dialogue and quest systems

[The Herb Adventure](EN-Quest-RPG) uses a quest state machine. An NPC has a fixed grid position; `near()` permits interaction only at Manhattan distance 1. Diagonal neighbors do not qualify. `btnp('z')` triggers one interaction attempt per fresh press.

| State | Condition | Action | Next state |
| --- | --- | --- | --- |
| `new` | Beside G | Explain quest | `active` |
| `active` | No herb | Display hint | `active` |
| `active` | Herb held | Remove herb, grant 5 coins | `done` |
| `done` | Beside G | Say thanks | `done` |

The reward belongs to the state transition, preventing repeated payouts. The herb can only be collected after accepting the quest. Dialogue consists of short status messages, not a branching dialogue tree. For larger games use stable NPC IDs, translation keys and a list of possible response actions. Keep logic independent of `draw()`.

## Exercise

Add a second quest stage (such as delivering an item to another NPC). Test items, coins and state before and after each transition. NPCs should remain available after quest completion. For longer text, add line breaks or constrain displayed text length.

Next: [Inventory and trading](EN-Inventory-Trade), [Localization](EN-Localization).
