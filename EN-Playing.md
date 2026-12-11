[Deutsch](DE-Spielen) · [English](EN-Playing) · [Wiki / Home](Home)

# Playing & controls

## Start a game

1. Download a trusted cartridge from the [App Store](https://github.com/ProfPlanloz/py16_appstore/tree/main/carts).
2. Place the `.p16` or `.pdf` file in the cartridge directory `~/.py16/carts/` (unless configured differently).
3. Launch the console, select the game in the BIOS and press Enter.

**Only run trusted cartridges.** They contain Python code. See [Safety](EN-Safety).

## Controls

Game controls depend on the cartridge. The API provides arrow keys, Z, X, A, S, Space, Enter and Shift, as well as mouse and gamepad input.

| Key | System function |
| --- | --- |
| F11 | Toggle fullscreen |
| F12 | Return to BIOS / system menu |
| Esc | Leave editor or quit game |
| Ctrl+R | Start or stop screen recording |

## Configuration

Default file: `~/.py16/config.json`. The cartridge directory can also be set using `PY16_CARTS_DIR`. Example:

```json
{
  "fullscreen": true,
  "display_scale": "auto",
  "boot_cart": "boot.p16",
  "boot_countdown": 3
}
```

Merge these settings into the existing file rather than replacing it blindly. Recordings are stored in `~/.py16/recordings/` by default. MP4 is available with the optional recording dependencies; otherwise GIF is used.

Next: [Cartridges and PDF](EN-Cartridges).
