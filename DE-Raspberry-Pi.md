[Deutsch](DE-Raspberry-Pi) · [English](EN-Raspberry-Pi) · [Wiki / Home](Home)

# Raspberry Pi und Einplatinencomputer

## Installation auf Raspberry Pi OS

1. Sichere die vorhandene SD-Karte. Verwende [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/imager.html), um Raspberry Pi OS mit Desktop auf ein geeignetes Bootmedium zu schreiben. Das löscht das gewählte Medium.
2. Starte die grafische Sitzung, öffne ein Terminal und installiere PY16 unter einem normalen Benutzerkonto, nicht als root. Neuere Raspberry Pi OS-Versionen verlangen virtuelle Python-Umgebungen für pip.

```bash
sudo apt update
sudo apt install git python3-venv
git clone https://github.com/ProfPlanloz/py16.git ~/py16-src
python3 -m venv ~/.py16-venv
~/.py16-venv/bin/python -m pip install --upgrade pip
~/.py16-venv/bin/python -m pip install "$HOME/py16-src[all]"
~/.py16-venv/bin/python -m py16
```

Bei fehlenden Wheels oder SDL-Abhängigkeiten zuerst die Fehlermeldung prüfen; die Schritte wurden nicht auf einem Pi ausgeführt. NumPy ist für Mode 7 empfohlen. Für ein Minimalsetup kann `[all]` entfallen.

## Konfiguration

Sichere eine vorhandene `~/.py16/config.json`. Beispiel für Vollbild, Boot-Cartridge und sichere Deaktivierung des Auto-Boots bei Bedarf (`boot_cart: null`):

```json
{"carts_dir":"~/.py16/carts","boot_cart":"boot.p16","boot_countdown":3,"fullscreen":true,"display_scale":"auto","hide_cursor":"auto"}
```

`PY16_CARTS_DIR` überschreibt den Cartridge-Ordner. F11 wechselt Vollbild, F12 führt zum BIOS/Power-Menü. Teste zunächst die Anwendung manuell. Für Autostart kann ein Desktop-Autostarteintrag die volle venv-Python-Pfadangabe verwenden; die genaue Methode hängt von der Desktop-Sitzung ab. Behalte einen Zugang zum Desktop und Terminal. Keine pauschalen passwortlosen sudo-Rechte vergeben; System herunterfahren über das Betriebssystem.

Quellen: [Pi OS und venv](https://www.raspberrypi.com/documentation/computers/os.html) · [PY16 config.py](https://github.com/ProfPlanloz/py16/blob/main/py16/config.py) · [Hardware-Aufbau](DE-Hardware-Konsole).
