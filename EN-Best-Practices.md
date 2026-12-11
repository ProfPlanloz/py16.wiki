[Deutsch](DE-Best-Practices) · [English](EN-Best-Practices) · [Wiki / Home](Home)

# Best practices and programming conventions

These are recommendations for your own PY16 games and plugins, not a mandatory project standard.

## Organization

A single file is enough for small games. As logic grows, separate input, gameplay, rendering and persistence. Avoid circular imports; call `py16.run` only in the starter. Modular games may require [PY16 Archiv](EN-Archive) for distribution; external files are not automatically embedded in PDF cartridges.

| Area | Convention |
| --- | --- |
| Names | `snake_case` for functions/variables, `UPPER_CASE` for constants |
| Coordinates | Name tile, world, screen and window coordinates distinctly |
| Time | Specify units in names or comments (`frames`, `ms`, `seconds`) |
| Game state | `init` resets everything needed for a new game |
| Input | `btn` for held movement, `btnp` for one-shot actions |
| Graphics | Deliberately reset camera and blend mode; render UI separately |
| Data | Version, type/value validation and understandable errors |
| Language | Stable IDs and separate translations |
| Security | Trusted cartridges only; no secrets in code or PDF |

## Example project structure

```text
my_game/
  main.py
  game.py
  assets/
  tests/
  README.md
  LICENSE
```

This is a suggested layout. A `.p16` export does not automatically include all files. Check actual packaging before publishing. Avoid absolute local paths for bundled assets; test startup from a different working directory. Pure logic functions make independent learning games easy to test without Pygame.

## Before release

1. Record your version and tested engine version; check asset licenses and authors.
2. Capture examples and screenshots from real runtime; label diagrams as schematic.
3. Complete the [tests](EN-Cartridge-Tests) and [publishing checklist](EN-Publishing).
4. Maintain manual and controls in both languages; back up old saves and explain migrations.

---

[Developer workshop](EN-Workshop)
