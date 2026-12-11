[Deutsch](DE-Archiv) · [English](EN-Archive) · [Wiki / Home](Home)

# PY16 Archiv: Spiele veröffentlichen

[p16archiv](https://github.com/ProfPlanloz/py16_archiv) (README v2.2.0) packt Dateien in `.p16archiv`-Archive und erzeugt selbstentpackende SFX-Cartridges für modulare Spiele. Die GUI benötigt Python 3.9+ und Tkinter. Starte aus dem übergeordneten Ordner des Pakets:

```bash
python3 -m p16archiv
```

## Modulares Spiel verteilen

1. Add Folder: den gesamten Projektordner hinzufügen.
2. Detect: den Python-Starter auswählen und Cache-Dateien ausschließen.
3. SFX-Design und Handbuch bei Bedarf anpassen.
4. SFX-Kompression AUTO oder ZLIB wählen; als SFX-Cart `.py` speichern.
5. Die Python-Cartridge in PY16 öffnen, mit F5 `.p16` und `.pdf` speichern; mit F7 PDF-Metadaten anpassen.
6. Beim Öffnen des SFX-Carts Z/A zum Entpacken drücken, anschließend erneut Z/A zum Start.

Die Desktop-Kompression bietet STORE, ZLIB, LZMA, BZIP2 und AUTO; die SFX-Kompression STORE, ZLIB und AUTO. Verify Archive prüft Dateihashes und Pfade, führt aber keinen Code aus. Die Integritätsprüfung belegt nicht die Vertrauenswürdigkeit des Autors. Bestehende abweichende Dateien werden nicht überschrieben; bei Fehlern Sicherung erstellen und Installationsordner prüfen. SFX-PDFs können native Laufzeit benötigen, der Web Player ist nicht allgemein kompatibel.

[Archiv-README](https://github.com/ProfPlanloz/py16_archiv/blob/main/README.md) · [Sicherheit](DE-Sicherheit).
