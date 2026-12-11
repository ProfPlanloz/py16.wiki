[Deutsch](DE-PY16OS-Handbuch) · [English](EN-PY16OS-Guide) · [Wiki / Home](Home)

# PY16OS – Anwenderhandbuch

PY16OS ist eine Desktop-Umgebung innerhalb der Fantasy-Konsole, kein Ersatz für Windows, Linux oder macOS. Der App-Store-Index führt PY16OS als Version 1.1 mit englischer Sprache und GPLv3. Das System enthält Fensterverwaltung, Taskleiste, sieben eingebaute Apps (NOTES, CMD, PAINT, CALC, THEME, FILES, PLAYER) und ein Python-Plugin-System.

## Einstieg

1. [Native PY16 installieren](DE-Installation). Lade die [PY16OS-PDF](https://github.com/ProfPlanloz/py16_appstore/blob/main/carts/py16os.pdf) aus dem Repository herunter.
2. Prüfe die Herkunft, öffne sie als [Cartridge](DE-Cartridges) und starte über das BIOS. Das PDF ist nicht nur ein Handbuch, sondern enthält ausführbaren Code.
3. Entdecke die Desktop-Oberfläche und die Apps. F12 ist die Rückkehr zum BIOS der nativen Konsole. Maus oder Steuerkreuz bewegen den Cursor; Linksklick oder Z wählt aus und zieht; Rechtsklick oder X öffnet das Kontextmenü (OPEN, MOVE, DELETE, NEW TXT, ADD); Start oder Enter öffnet das Startmenü.

## Apps entdecken

| App | Zweck | Dateien |
| --- | --- | --- |
| B-IMG | 16×16-Pixel-Grafik, Stift, Füllen, Radierer und weitere Werkzeuge | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/b-img_app) |
| Canvas256 | Canvas-Grafik | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/canvas256_app) |
| Calendar | Kalender | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/calendar_app) |
| Sheets | CSV-Tabellen | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/sheets_app) |
| News | RSS, Netzwerkzugriff | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/news_app) |
| QRCode | QR-Code-Generator | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/qr_code_generator) |
| Ollama | Chat-Anwendung | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/ollama_chat_app) |
| Weather | Wetterdaten, Netzwerkzugriff | [Ordner](https://github.com/ProfPlanloz/py16_appstore/tree/main/apps/weather_app) |

Diese Angaben beschreiben den Bibliotheksbestand, nicht zwingend vorinstallierte Apps. Die App-Ordner enthalten häufig `.py` und `.p16img`. Der Index nennt pro Eintrag `files`, `license`, `version`, `author`, `lang` und `tags`. Netzwerk-Apps können Internet, erreichbare Dienste und zusätzliche Konfiguration benötigen. Ollama-Endpunkt und konkrete Abhängigkeiten sind hier nicht verifiziert.

## Grafik und Assets

Der App Store führt `.p16img`-Icons, `.p16canvas`-Hintergründe, `.p16mov`-Animationen und `.p16sheet`-Assets. Prüfe die Lizenz jedes Eintrags. B-IMG und Canvas256 sind Grafik-Apps in PY16OS; PY16 Studio ist dagegen ein separates Desktop-Programm.

## Installation eigener Apps und Sicherheit

Eigene Apps sind `.py`-Dateien im Ordner `apps/` im Arbeitsverzeichnis, aus dem PY16 gestartet wurde. PY16OS lädt sie beim Start. Im Terminal (CMD) lädt `RELOAD` neue Dateien nach und `APPS` listet die geladenen; weitere Befehle sind u. a. `HELP`, `LS`, `CD`, `CAT`, `RUN`, `EDIT` und `PLAY`. Schritt für Schritt: [Eine eigene PY16OS-App schreiben](DE-PY16OS-App). Apps sind Python-Code, keine isolierten Browser-Apps. Nur vertrauenswürdige Apps ausführen; sichere eigene Dateien vor Updates. Browser-Kompatibilität nicht voraussetzen.

Quellen: [App Store README](https://github.com/ProfPlanloz/py16_appstore/blob/main/README.md) · [Index](https://github.com/ProfPlanloz/py16_appstore/blob/main/index.json) · [B-IMG Quellcode](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/b-img_app/b-img_app.py) · [Sicherheit](DE-Sicherheit)

Siehe auch: [Plugin-Schnittstelle](DE-PY16OS-Plugins) · [Eine eigene PY16OS-App schreiben](DE-PY16OS-App)
