[Deutsch](DE-Raspberry-Pi) · [English](EN-Raspberry-Pi) · [Wiki / Home](Home)

# Raspberry Pi and single-board computers

## Installation on Raspberry Pi OS

1. Back up the existing SD card. Use [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/imager.html) to write Raspberry Pi OS with desktop to suitable boot media. This erases the selected medium.
2. Start the graphical session, open a terminal and install PY16 as a regular user, not root. Recent Raspberry Pi OS releases require virtual environments for pip.

```bash
sudo apt update
sudo apt install git python3-venv
git clone https://github.com/ProfPlanloz/py16.git ~/py16-src
python3 -m venv ~/.py16-venv
~/.py16-venv/bin/python -m pip install --upgrade pip
~/.py16-venv/bin/python -m pip install "$HOME/py16-src[all]"
~/.py16-venv/bin/python -m py16
```

If wheels or SDL dependencies are unavailable, inspect the error first; these steps have not been run on a Pi. NumPy is recommended for Mode 7. Omit `[all]` for a minimal installation.

## Configuration

Back up an existing `~/.py16/config.json`. Example for fullscreen and boot cartridge; set `boot_cart` to `null` to disable auto-boot if necessary:

```json
{"carts_dir":"~/.py16/carts","boot_cart":"boot.p16","boot_countdown":3,"fullscreen":true,"display_scale":"auto","hide_cursor":"auto"}
```

`PY16_CARTS_DIR` overrides the cartridge directory. F11 toggles fullscreen; F12 returns to BIOS/power menu. Test manually first. A desktop autostart entry can use the full venv Python path; the exact method depends on the desktop session. Retain access to desktop and terminal. Do not grant blanket passwordless sudo permissions; shut down through the operating system.

Sources: [Pi OS and venv](https://www.raspberrypi.com/documentation/computers/os.html) · [PY16 config.py](https://github.com/ProfPlanloz/py16/blob/main/py16/config.py) · [Hardware build](EN-Hardware-Console).
