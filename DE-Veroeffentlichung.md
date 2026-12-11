[Deutsch](DE-Veroeffentlichung) · [English](EN-Publishing) · [Wiki / Home](Home)

# Spiele veröffentlichen und verteilen

## Zielformat wählen

| Ziel | Format | Hinweise |
| --- | --- | --- |
| Native Konsole | `.p16` | Spielcode und Assets in einer Cartridge |
| Spiel plus Handbuch | `.pdf` | Eingebettete Cartridge, Cover, Anleitung |
| Mehrdatei-Projekt | SFX-Cartridge über PY16 Archiv | Extraktion und Start in nativer Konsole |
| Webseite | kompatible Cartridge und Web Player | Browser-Einschränkungen beachten |
| Studio-Produktion | `.p16layers`, `.p16sheet*`, weitere Assets | Keine fertigen Spiele |

## Release-Checkliste

- [ ] Versionsnummer, Titel, Autor, Lizenz und Steuerung dokumentiert.
- [ ] Spiel startet aus einer frischen Kopie, nicht nur aus dem Editor.
- [ ] Neustart, Spielende, Speicherstände und fehlende Dateien geprüft.
- [ ] F5 oder PDF-Export ausgeführt; erzeugte Cartridge getrennt geladen.
- [ ] PDF-Handbuch, Cover, eingebettete Cartridge und Bilder geprüft.
- [ ] Native Abhängigkeiten und benötigte Python-Version angegeben.
- [ ] Bei Browser-Freigabe echten Web Player separat getestet.
- [ ] Eigene und fremde Assets auf Weitergaberechte geprüft.
- [ ] Keine privaten Daten, Zugangsdaten, absoluten Entwicklerpfade oder Testdateien im Paket.

## PDF-Anleitung

```python
# @manual
# @description
# A short game description.
# @controls
# Arrows: Move
# Z: Action
# @credits
# Author: Your name
# @end
```

F7 bearbeitet Cover und Bilder; `@image` referenziert Handbuchbilder. Prüfe die Ausgabe mit einem PDF-Viewer und danach mit PY16. Ein PDF-Cart ist keine Sandbox und kein Kopierschutz.

## Verteilen

Veröffentliche ein GitHub-Release mit Version, Änderungen und Download-Dateien. Die [App-Store-Bibliothek](https://github.com/ProfPlanloz/py16_appstore) enthält eine `index.json` mit Metadaten wie Name, Lizenz und Dateipfaden. Ein Eintrag dort ist eine separate redaktionelle Änderung; diese Anleitung verändert den Store nicht. Beachte die [Archiv-Anleitung](DE-Archiv), die [Web-Player-Anleitung](DE-Web-Player) und [Sicherheit](DE-Sicherheit).

---

Quellcode: [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_pdf.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_pdf.py)
