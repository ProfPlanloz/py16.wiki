[Deutsch](DE-Kompatibilitaet) · [English](EN-Compatibility) · [Wiki / Home](Home)

# Compatibility matrix

This matrix describes documented capabilities, not certified combinations. Snapshot: console package 1.2, Studio README 1.9, Archive README 2.2.0, PY16OS 1.1 per App Store index. Components have independent version numbers.

| Input / task | Native PY16 | Studio | Web Player | Archive / PY16OS |
| --- | --- | --- | --- | --- |
| `.p16` / playable PDF | Load and play | New native preview `.p16` | Compatible carts, no guarantee | Archive can generate native launchers |
| Python game with external modules | Host dependencies apply | No complete game logic | Often unsuitable | Archive SFX for modular projects |
| Studio sheet, tileset, map | After atlas export | Edit | After export and testing | Not directly playable |
| Object/track JSON | Interpreted by game code | Create | Check game code and browser | Distribute separate files |
| `.p16archiv` | SFX launcher required | No direct export | Do not assume | Archive packs/unpacks |
| PY16OS app `.py` | OS cartridge required | No OS plugin editor | Do not assume | PY16OS plugin convention |
| `.p16img`/`.p16canvas`/`.p16mov` | Format-specific code required | Check Canvas/Sprite formats | Not directly playable | Appropriate PY16OS app |

## Pre-release test matrix

Native launch, F5/F8 round trip, PDF attachment, external files, gamepad, audio, Windows/Linux/macOS as appropriate, Web Player separately. Studio requires Python 3.10+ per README; Archive Python 3.9+ with Tkinter per README; native PY16 Python 3.9+ per package configuration. Record the version and Git commit actually tested. Mark untested platforms explicitly.

[Asset formats](EN-Asset-Formats) · [Publishing](EN-Publishing) · [Ecosystem](EN-Ecosystem).
