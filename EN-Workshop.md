[Deutsch](DE-Werkstatt) · [English](EN-Workshop) · [Wiki / Home](Home)

# Developer workshop: games and applications

This learning path builds on [advanced development](EN-Development) and the [technical reference](EN-Technical-Reference). All programs and tests are also available as files in the main repository's [`examples/wiki`](https://github.com/ProfPlanloz/py16/tree/main/examples/wiki) folder. Install the plugin examples like any [PY16OS app](EN-PY16OS-App).

| Topic | Goal |
| --- | --- |
| [Advanced PY16OS application development](EN-Advanced-PY16OS) | App state and lifecycle |
| [Build your own pixel graphics tool](EN-Pixel-Tool) | Pixel grid, undo and eyedropper |
| [User interfaces, windows, buttons and dialogs](EN-UI-Dialogs) | Consistent hit boxes and modal dialogs |
| [Network functions and online apps](EN-Network-Apps) | HTTPS worker, queue and error cases |
| [Procedural worlds and map generation](EN-Procedural-Worlds) | Deterministic, reachable mazes |
| [Advanced game physics](EN-Game-Physics) | Gravity, rebound and substeps |
| [Games with artificial intelligence: minimax](EN-Minimax-AI) | Local strategic AI |
| [Localization and multilingual games](EN-Localization) | Language switching and fallback |
| [Testing your own cartridges](EN-Cartridge-Tests) | Nine reproducible tests |
| [Best practices and programming conventions](EN-Best-Practices) | Structure and release checklist |

Run each game with `python filename.py`. The plugin examples (`wiki_pixel_app.py`, `wiki_network_app.py`) have no private game loop. `test_wiki_examples.py` does not start a console or open a network connection.

Next, level 5: [Project workshop: games and graphics](EN-Project-Workshop).
