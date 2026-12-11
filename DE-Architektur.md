[Deutsch](DE-Architektur) · [English](EN-Architecture) · [Wiki / Home](Home)

# Engine-Architektur

## Schichten des Systems

```mermaid
flowchart TD
  U[Cartridge Python-Code] --> A[Öffentliche py16 API]
  A --> C[Core und Laufzeit]
  A --> G[Grafik Sprites Maps Mode 7]
  A --> I[Eingabe und Controller]
  A --> S[Audio Tracker Samples]
  C --> T[Gemeinsamer Zustand]
  G --> T
  I --> T
  S --> T
  T --> P[Pygame]
  T --> F[Cartridge-Datei und PDF]
  E[Interne Editoren] --> T
```

`__init__.py` exportiert die öffentliche API, `core.py` enthält die Hauptschleife, `state.py` den veränderlichen Zustand. `cart.py` und `cart_runtime.py` behandeln Speicherung und Wechsel. Die Darstellung ist vereinfacht; sie ist kein exakter Importgraph.

## Ein Frame

```mermaid
flowchart TD
  A[Ereignisse und Eingabe] --> B{Editor oder Spiel?}
  B -->|Spiel| C[update]
  B -->|Editor| D[Editor-Logik]
  C --> E[draw]
  D --> F[Editor zeichnen]
  E --> G[Ausgabe und Frame-Limit]
  F --> G
  G --> A
```

`init()` setzt Anfangsdaten; `update()` ändert Spiellogik, `draw()` stellt den Zustand dar. Das Ziel sind 60 FPS, kein garantierter Takt. Der tatsächliche Core verarbeitet weitere Schritte wie Audio, Cartridge-Wechsel und Aufnahme. Nutze `py16.fps()` für Messungen. `py16.t()` liefert Frames, nicht Sekunden.

## Entwurfsregeln

- Spiellogik möglichst unabhängig von der Darstellung halten.
- `init()` reproduzierbar gestalten; bei Neustart Punkte, Listen und Zeit zurücksetzen.
- Grafik-API nutzen statt internen Zustand direkt zu verändern.
- Mehrere Dateien über [PY16 Archiv](DE-Archiv) verpacken und getrennt testen.
- Cartridge-Code ist normaler Python-Code ohne Sandbox; [Sicherheitsregeln](DE-Sicherheit) gelten auch für Entwicklung.

---

Quellcode: [__init__.py](https://github.com/ProfPlanloz/py16/blob/main/py16/__init__.py) · [core.py](https://github.com/ProfPlanloz/py16/blob/main/py16/core.py) · [state.py](https://github.com/ProfPlanloz/py16/blob/main/py16/state.py) · [cart.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart.py) · [cart_runtime.py](https://github.com/ProfPlanloz/py16/blob/main/py16/cart_runtime.py)
