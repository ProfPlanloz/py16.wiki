[Deutsch](DE-Startseite) · [English](EN-Home) · [Wiki / Home](Home)

# Home

PY16 is a Python and Pygame fantasy console inspired by the 16-bit era. It combines a game runtime with built-in tools for graphics, sound, music and programming. Games can be distributed as native cartridges or playable PDF files with manuals.

## Where would you like to begin?

| I want to … | Start here |
| --- | --- |
| Play games | [Installation](EN-Installation) → [Playing & controls](EN-Playing), or without installing in the [Web Player](https://profplanloz.github.io/py16-web-player/) |
| Learn Python | [PY16 as a Python learning platform](EN-Python-Learning): a learning path with no game development experience required |
| Build my own game | [Your first game](EN-First-Game) → [Learning path with six games](EN-Tutorials) |
| Look something up | [API reference](EN-API) · [API index](EN-API-Index) · [Glossary](EN-Glossary) · [General index](EN-General-Index) |

## Technical specifications

| Feature | Specification |
| --- | --- |
| Display | 256 × 224 pixels, 60 FPS |
| Palette | 256 palette indices; no persistent custom RGB palette |
| Sprite sheet | 256 × 256 pixels, 1024 8 × 8 sprites |
| Sprite size | 8 × 8 to 64 × 64 pixels |
| Map | 4 layers of 128 × 128 tiles |
| Sound | 8 channels, 4 waveforms, ADSR, PWM |
| Samples | 16 WAV/OGG slots |
| Language | Python |
| Cartridge | `.p16` or `.pdf` with embedded cartridge |

Additional features include multiple map layers, Mode 7, split screen, gamepad support, particles, scanline effects and screen recording.

## Learning path in five levels

| Level | Page | Content |
| --- | --- | --- |
| 1 | [Your first game](EN-First-Game) | Game loop, input, drawing |
| 2 | [Six games](EN-Tutorials) | Pong, space shooter, platformer, RPG, save game, Mode 7 racer |
| 3 | [Advanced game development](EN-Development) | Animation, camera, AI, Mode 7, sound, publishing |
| 4 | [Developer workshop](EN-Workshop) | Physics, minimax AI, localization, PY16OS apps, tests |
| 5 | [Project workshop](EN-Project-Workshop) | Herb Adventure, raycasting, level editor, weather, fonts |

All code examples are also available as files in the main repository's [`examples/wiki`](https://github.com/ProfPlanloz/py16/tree/main/examples/wiki) folder.

## Topics

- **Graphics and effects:** [Sprite memory and atlas](EN-Sprite-Memory) · [Sprite animation](EN-Animation) · [Camera, scrolling and parallax](EN-Camera) · [Tutorial: Particles and scanlines](EN-Visual-Effects) · [Advanced particle systems](EN-Advanced-Particles) · [Day/night cycles and weather effects](EN-Weather-Effects) · [Tutorial: Mode 7](EN-Mode7) · [Advanced Mode 7](EN-Advanced-Mode7) · [Pseudo-3D with raycasting](EN-Raycasting) · [Custom bitmap fonts and text rendering](EN-Bitmap-Fonts)
- **Game logic:** [Advanced game physics](EN-Game-Physics) · [Enemy AI and pathfinding](EN-AI) · [Games with artificial intelligence: minimax](EN-Minimax-AI) · [Dialogue and quest systems](EN-Dialogue-Quests) · [Inventory, items and trading](EN-Inventory-Trade) · [Procedural worlds and map generation](EN-Procedural-Worlds) · [Tutorial: Local multiplayer](EN-Multiplayer) · [Localization and multilingual games](EN-Localization)
- **Sound:** [Sound design and music production](EN-Sound-Design) · [Sound, music and sample editors](EN-Audio-Editors)
- **Editors and tools:** [Sprite and map editors](EN-Sprite-Map-Editor) · [Code and PDF editors](EN-Code-PDF-Editor) · [Build a custom level editor](EN-Custom-Level-Editor) · [Build your own pixel graphics tool](EN-Pixel-Tool) · [User interfaces, windows, buttons and dialogs](EN-UI-Dialogs)
- **Testing and publishing:** [Performance and debugging](EN-Debugging) · [Best practices and programming conventions](EN-Best-Practices) · [Testing your own cartridges](EN-Cartridge-Tests) · [Inspecting cartridges without execution](EN-Cartridge-Inspection) · [Publishing and distributing games](EN-Publishing)
- **Ecosystem:** [PY16 ecosystem](EN-Ecosystem) · [PY16 Studio](EN-Studio) · [PY16 Archiv](EN-Archive) · [Web Player](EN-Web-Player)
- **PY16OS:** [PY16OS and App Store](EN-PY16OS) · [PY16OS – user guide](EN-PY16OS-Guide) · [Writing a PY16OS desktop app](EN-PY16OS-App) · [PY16OS: plugin interface](EN-PY16OS-Plugins) · [Advanced PY16OS application development](EN-Advanced-PY16OS) · [Network functions and online apps](EN-Network-Apps)
- **Hardware:** [Raspberry Pi and single-board computers](EN-Raspberry-Pi) · [Building a dedicated PY16 hardware console](EN-Hardware-Console) · [Compatibility matrix](EN-Compatibility)
- **Reference:** [API reference](EN-API) · [API index](EN-API-Index) · [Technical reference handbook](EN-Technical-Reference) (file formats, compatibility) · [Engine architecture](EN-Architecture) · [Glossary](EN-Glossary) · [General index](EN-General-Index)

![Gameplay](https://raw.githubusercontent.com/ProfPlanloz/py16/main/docs/bf5.gif)

The main console is licensed under GPLv3. Individual games and assets may use other licenses. Cartridges contain executable Python code: [Safety & help](EN-Safety).
