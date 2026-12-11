[Deutsch](DE-Netzwerk-Apps) · [English](EN-Network-Apps) · [Wiki / Home](Home)

# Netzwerkfunktionen und Online-Anwendungen

Python kann in der nativen PY16 auf Netzwerkfunktionen zugreifen. Das ist keine Sandbox. Die Apps [News](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/news_app/news_app.py), [Weather](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/weather_app/weather_app.py) und [Ollama Chat](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/ollama_chat_app/ollama_chat_app.py) verwenden Hintergrundthreads und Timeouts. Unser Muster nutzt die Standardbibliothek und eine Queue, damit nur der Hauptthread den Fensterzustand ändert.

```mermaid
flowchart LR
    A[FETCH click] --> B[Worker thread]
    B --> C[HTTPS + bounded read]
    C --> D[Queue: result or error]
    D --> E[draw polls queue every frame]
    E --> F[draw renders status]
```

## Beispiel und Datenschutz

Die Demo sendet erst nach Klick auf FETCH eine HTTPS-Anfrage an die öffentliche GitHub-API für `ProfPlanloz/py16`. Es werden keine Zugangsdaten, Standortdaten oder Benutzereingaben übertragen; der Server erhält wie bei jeder Netzverbindung die IP-Adresse und Request-Header. Der Code akzeptiert nur die erwartete Repository-Kennung und liest maximal 64 KiB plus ein Byte. Kein `eval`, keine Ausführung von empfangenen Inhalten. Ein Timeout von fünf Sekunden begrenzt blockierende Socket-Operationen, ist aber keine harte Gesamtlaufzeit. Der Worker kann nach Schließen des Fensters noch bis zum Abschluss der Anfrage laufen; eine OS-Abbruchintegration ist nicht vorhanden.

PY16OS ruft `update` nur bei Mausereignissen im Fenster auf, `draw` dagegen jeden Frame. Deshalb holt `poll()` das Ergebnis auch in `draw` ab. Sonst bliebe LOADING... stehen, bis jemand erneut ins Fenster klickt.

## Fehlerfälle

- Offline, DNS, Zertifikatsfehler, HTTP-Fehler, Rate Limits: Anzeige NETWORK ERROR; bewusst erneut FETCH wählen.
- Ungültiges JSON, falsche Struktur, zu große Antwort: ablehnen.
- Während `busy` ist kein zweiter Request möglich. In einer Produktions-App zusätzlich Rate Limits, Backoff, Cache-Alter und Abbruch berücksichtigen.
- Keine privaten Tokens im Cartridge-Code oder im App Store ablegen. TLS-Prüfung nicht abschalten. URLs mit Benutzereingaben nur für bewusst zugelassene Ziele verwenden.

Die Demo wurde mit künstlichen Antworten und einer Queue geprüft, nicht mit einer echten HTTP-Anfrage oder im Web Player. Im Browser gelten andere Netzwerk- und Threadbeschränkungen; native Kompatibilität bedeutet keine Browser-Kompatibilität.

## Vollständiges Beispiel: `wiki_network_app.py`

Datei: [examples/wiki/wiki_network_app.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/wiki_network_app.py)

```python
"""Explicit, bounded HTTPS request in a worker; no network on startup."""
import json
from queue import Queue, Empty
from threading import Thread
from urllib.request import Request, urlopen

APP = {"id": "wiki_network", "name": "NETWORK LAB", "w": 144,
       "h": 84, "resizable": False}
URL = "https://api.github.com/repos/ProfPlanloz/py16"
LIMIT = 65536


def fetch_repo(opener=urlopen):
    req = Request(URL, headers={"User-Agent": "PY16-Wiki-Demo",
                                "Accept": "application/json"})
    with opener(req, timeout=5) as response:
        data = response.read(LIMIT + 1)
    if len(data) > LIMIT:
        raise ValueError("Response too large")
    obj = json.loads(data)
    if not isinstance(obj, dict) or obj.get("full_name") != "ProfPlanloz/py16":
        raise ValueError("Unexpected response")
    return "PY16 REPO FOUND"


def worker(out, fetch=fetch_repo):
    try:
        out.put(fetch())
    except Exception:
        out.put("NETWORK ERROR")


def init(win):
    win.update(out=Queue(maxsize=1), busy=False, message="PRESS FETCH")


def poll(win):
    """Take a finished result from the worker, if there is one."""
    if win["busy"]:
        try:
            win["message"] = win["out"].get_nowait()
            win["busy"] = False
        except Empty:
            pass


def update(win, lx, ly, mp, msp, mh):
    # PY16OS calls update only on mouse input inside the window.
    poll(win)
    if win["busy"]:
        return
    if mp and 8 <= lx < 80 and 46 <= ly < 60:
        win["busy"] = True
        win["message"] = "LOADING..."
        Thread(target=worker, args=(win["out"],), daemon=True).start()


def draw(win, wx, wy, ww, wh, active):
    import py16
    poll(win)  # draw runs every frame, so the result shows without a click
    py16.clip(wx, wy+14, ww, wh-14)
    try:
        py16.rectfill(wx, wy+14, ww, wh-14, 5)
        py16.text(win["message"], wx+8, wy+25, 7)
        py16.rectfill(wx+8, wy+46, 72, 14, 6 if win["busy"] else 11)
        py16.text("FETCH", wx+12, wy+50, 0)
    finally:
        py16.clip()
```

---

[Entwicklerwerkstatt](DE-Werkstatt)
