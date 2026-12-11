[Deutsch](DE-Projektwerkstatt) · [English](EN-Project-Workshop) · [Wiki / Home](Home)

# Project workshop: games and graphics

The project workshop builds on the [developer workshop](EN-Workshop). It provides a cohesive RPG, standalone graphics experiments and a custom level file format. All examples work without external assets. These are teaching examples, not engine extensions.

| Chapter | Learning goal |
| --- | --- |
| [The Herb Adventure](EN-Quest-RPG) | Game with quest, dialogue, inventory and shop |
| [Dialogue and quests](EN-Dialogue-Quests) | State machine |
| [Inventory and trading](EN-Inventory-Trade) | Safe state transitions |
| [Custom level editor](EN-Custom-Level-Editor) | Grid, file format and validation |
| [Advanced particles](EN-Advanced-Particles) | Emitters and particle budget |
| [Weather effects](EN-Weather-Effects) | Day/night and rain |
| [Raycasting](EN-Raycasting) | DDA and perspective walls |
| [Bitmap fonts](EN-Bitmap-Fonts) | Custom glyphs |
| [Python learning platform](EN-Python-Learning) | Learning path |
| [General index](EN-General-Index) | Navigate all chapters |

## Tests

The smoke test checks that every example starts and runs in the engine. From the main repository, run:

```bash
python tools/wiki_examples.py smoke examples/wiki
```

The [unit tests](EN-Cartridge-Tests) additionally check the game logic of the workshop examples. Sound, export and hardware still need manual testing.
