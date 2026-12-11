[Deutsch](DE-Spielen) · [English](EN-Playing) · [Wiki / Home](Home)

# Spielen & Steuerung

## Ein Spiel starten

1. Lade eine vertrauenswürdige Cartridge aus dem [App Store](https://github.com/ProfPlanloz/py16_appstore/tree/main/carts).
2. Lege die `.p16`- oder `.pdf`-Datei im Cartridge-Verzeichnis `~/.py16/carts/` ab (sofern nicht anders konfiguriert).
3. Starte die Konsole, wähle das Spiel im BIOS und drücke Enter.

**Nur vertrauenswürdige Cartridges ausführen.** Sie enthalten Python-Code. Siehe [Sicherheit](DE-Sicherheit).

## Steuerung

Die Spielsteuerung hängt von der jeweiligen Cartridge ab. Die API stellt unter anderem Pfeiltasten, Z, X, A, S, Leertaste, Enter und Shift sowie Maus und Gamepads bereit.

| Taste | Systemfunktion |
| --- | --- |
| F11 | Vollbild umschalten |
| F12 | Zurück zum BIOS / Systemmenü |
| ESC | Editor verlassen bzw. Spiel beenden |
| Ctrl+R | Bildschirmaufnahme starten oder stoppen |

## Konfiguration

Standarddatei: `~/.py16/config.json`. Das Cartridge-Verzeichnis kann auch mit `PY16_CARTS_DIR` gesetzt werden. Beispiel:

```json
{
  "fullscreen": true,
  "display_scale": "auto",
  "boot_cart": "boot.p16",
  "boot_countdown": 3
}
```

Ergänze vorhandene Einstellungen, statt die gesamte Datei blind zu ersetzen. Aufnahmen liegen standardmäßig in `~/.py16/recordings/`. Mit den optionalen Recording-Abhängigkeiten ist MP4 möglich, ansonsten GIF.

Weiter: [Cartridges und PDF](DE-Cartridges).
