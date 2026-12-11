[Deutsch](DE-Netzwerk-Apps) · [English](EN-Network-Apps) · [Wiki / Home](Home)

# Network functions and online apps

Python can access networking in the native PY16. It is not a sandbox. [News](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/news_app/news_app.py), [Weather](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/weather_app/weather_app.py) and [Ollama Chat](https://github.com/ProfPlanloz/py16_appstore/blob/main/apps/ollama_chat_app/ollama_chat_app.py) use background threads and timeouts. Our pattern uses the standard library and a queue so only the main thread modifies window state.

```mermaid
flowchart LR
    A[FETCH click] --> B[Worker thread]
    B --> C[HTTPS + bounded read]
    C --> D[Queue: result or error]
    D --> E[draw polls queue every frame]
    E --> F[draw renders status]
```

## Example and privacy

The demo sends an HTTPS request to the public GitHub API for `ProfPlanloz/py16` only after clicking FETCH. No credentials, location data or user input are transmitted; the server receives the IP address and request headers as with any network connection. The code accepts the expected repository identifier only and reads at most 64 KiB plus one byte. No `eval` or execution of response content. A five-second timeout bounds blocking socket operations but is not a hard overall deadline. The worker may finish after the window closes; no OS cancellation integration is provided.

PY16OS calls `update` only on mouse input inside the window, but `draw` every frame. That is why `poll()` also collects the result in `draw`; otherwise LOADING... would stay until someone clicks the window again.

## Error cases

- Offline, DNS, certificate errors, HTTP errors or rate limits: show NETWORK ERROR; deliberately choose FETCH again.
- Invalid JSON, unexpected structure or oversized reply: reject.
- While `busy`, a second request is blocked. Production apps should also consider rate limits, backoff, cache age and cancellation.
- Never embed private tokens in cartridge code or the App Store. Do not disable TLS validation. Allow only deliberately approved destinations when accepting user URLs.

The demo was tested using simulated responses and a queue, not actual HTTP or the Web Player. Browsers impose different networking and threading restrictions; native compatibility does not imply browser compatibility.

## Complete example: `wiki_network_app.py`

File: [examples/wiki/wiki_network_app.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/wiki_network_app.py)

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

[Developer workshop](EN-Workshop)
