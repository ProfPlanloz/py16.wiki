[Deutsch](DE-PY16OS-Handbuch) · [English](EN-PY16OS-Guide) · [Wiki / Home](Home)

# PY16OS – user guide

PY16OS is a desktop environment inside the fantasy console, not a replacement for Windows, Linux or macOS. The App Store index lists PY16OS version 1.1 with English language and GPLv3. It includes a window manager, taskbar, seven built-in apps (NOTES, CMD, PAINT, CALC, THEME, FILES, PLAYER) and a Python plugin system.

## Getting started

1. [Install native PY16](EN-Installation). Download the [PY16OS PDF](https://github.com/ProfPlanloz/py16_appstore/blob/main/carts/py16os.pdf) from the repository.
2. Verify its origin, open it as a [cartridge](EN-Cartridges) and launch via BIOS. The PDF is not merely a manual; it contains executable code.
3. Explore the desktop and apps. F12 returns to the native console BIOS. Mouse or D-pad moves the cursor; left click or Z selects and drags; right click or X opens the context menu (OPEN, MOVE, DELETE, NEW TXT, ADD); Start or Enter opens the start menu.

## Discover apps

| App | Purpose | Files |
| --- | --- | --- |
| B-IMG | 16×16 pixel graphics, pencil, fill, eraser and other tools | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/b-img_app) |
| Canvas256 | Canvas graphics | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/canvas256_app) |
| Calendar | Calendar | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/calendar_app) |
| Sheets | CSV spreadsheets | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/sheets_app) |
| News | RSS, network access | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/news_app) |
| QRCode | QR code generator | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/qr_code_generator) |
| Ollama | Chat app | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/ollama_chat_app) |
| Weather | Weather data, network access | [Folder](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/weather_app) |

These describe library contents, not necessarily preinstalled apps. App folders often contain `.py` and `.p16img`. The index lists `files`, `license`, `version`, `author`, `lang` and `tags` for each entry. Network apps may require internet access, available services and extra configuration. Ollama endpoint and specific dependencies have not been verified here.

## Graphics and assets

The App Store lists `.p16img` icons, `.p16canvas` wallpapers, `.p16mov` animations and `.p16sheet` assets. Check each entry’s license. B-IMG and Canvas256 are graphics apps within PY16OS; PY16 Studio is a separate desktop program.

## Installing custom apps and safety

Custom apps are `.py` files in the `apps/` folder of the working directory PY16 was started from. PY16OS loads them at startup. In the terminal (CMD), `RELOAD` loads new files and `APPS` lists the loaded ones; other commands include `HELP`, `LS`, `CD`, `CAT`, `RUN`, `EDIT` and `PLAY`. Step by step: [Write your own PY16OS app](EN-PY16OS-App). Apps are Python code, not isolated browser apps. Run only trusted apps and back up your files before updates. Do not assume browser compatibility.

Sources: [App Store README](https://github.com/ProfPlanloz/py16_appstore/blob/main/README.md) · [Index](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) · [B-IMG source](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Safety](EN-Safety)

See also: [Plugin interface](EN-PY16OS-Plugins) · [Write your own PY16OS app](EN-PY16OS-App)
