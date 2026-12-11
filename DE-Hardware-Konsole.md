[Deutsch](DE-Hardware-Konsole) · [English](EN-Hardware-Console) · [Wiki / Home](Home)

# Eine eigene PY16-Hardware-Konsole bauen

PY16 ist Software, kein festgelegtes Hardwaredesign. Dieser Vorschlag ist ein modularer Aufbau ohne eigene Netzspannungsverdrahtung. Ein Raspberry Pi oder kompatibler Linux-SBC ist eine mögliche Plattform, keine geprüfte Mindestanforderung.

| Bauteil | Aufgabe |
| --- | --- |
| SBC mit passendem Netzteil | Linux und PY16 ausführen |
| Bootmedium | Betriebssystem, Python, Cartridges und Backups |
| HDMI-Bildschirm oder TV | Ausgabe, möglichst ganzzahlige Pixelskalierung |
| USB/Bluetooth-Gamepad und Tastatur | Spielen, F-Tasten, Wartung |
| Gehäuse, geeignete Kühlung | Mechanischer Schutz und Temperaturkontrolle |
| Audioausgabe | HDMI oder kompatibles Audiogerät |

```mermaid
flowchart LR
    A[Gamepad und Tastatur] --> B[SBC mit Linux und PY16]
    C[Bootmedium] --> B
    D[Passendes Netzteil] --> B
    B --> E[HDMI Bildschirm]
    B --> F[Audio]
```

## Aufbau und Abnahme

1. Board im geeigneten Gehäuse montieren, Bildschirm und Eingabegeräte anschließen, korrektes Netzteil zuletzt verbinden. Herstellerangaben zu Stromversorgung, Kühlung und Anschlüssen beachten.
2. [Raspberry-Pi-Installation](DE-Raspberry-Pi) durchführen; zuerst in der Desktop-Sitzung spielen. BIOS und F12 testen.
3. Einen vertrauenswürdigen Boot-Cart wählen. F11/Vollbild, Gamepad-Zuordnung, Audio und Mode-7-Performance kontrollieren. Auf stabile 60 FPS zielen, nicht garantieren.
4. Erst dann Autostart konfigurieren. SD-Karte bzw. Konfiguration und Spiele sichern; Wiederherstellung und normales Herunterfahren testen. Nicht einfach die Versorgung trennen, solange das System schreibt.

Für ein Handheld sind Akku, Ladeschaltung, Display, Wärme und mechanische Sicherheit eigene Entwicklungsaufgaben. Dieser Leitfaden spezifiziert weder Akkuverdrahtung noch ein geprüftes Gehäuse. Verwende für den ersten Prototyp geprüfte Standardkomponenten und keine offenen Netzspannungs- oder improvisierten Lithium-Schaltungen.

[Offizielle Pi-Einrichtung](https://www.raspberrypi.com/documentation/computers/getting-started.html) · [Performance](DE-Debugging).
