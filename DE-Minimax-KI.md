[Deutsch](DE-Minimax-KI) · [English](EN-Minimax-AI) · [Wiki / Home](Home)

# Spiele mit künstlicher Intelligenz: Minimax

Nicht jede Spiel-KI benötigt ein neuronales Netz oder einen Onlinedienst. Für kleine, deterministische Brettspiele mit zwei Spielern und vollständiger Information ist Minimax geeignet. Dieses Beispiel ergänzt die [Wegfindung](DE-KI) um strategische Entscheidungen.

## Spiellogik

Ein Brett ist ein unveränderliches Tupel mit neun Einträgen: `0` = frei, `1` = Mensch (X), `-1` = Computer (O). `winner` prüft acht Gewinnlinien. Minimax bewertet Endzustände mit +1, 0 oder −1 aus Sicht des Menschen. Der Mensch maximiert, der Computer minimiert den Wert. Das Ergebnis wird für Brett und Zugspieler gecacht. Bei Gleichstand wird der erste beste Zug gewählt.

```mermaid
flowchart TD
    A[Current board] --> B{Terminal?}
    B -->|Yes| C[Return win / draw / loss]
    B -->|No| D[Evaluate legal moves]
    D --> E{Human turn?}
    E -->|Yes| F[Maximum score]
    E -->|No| G[Minimum score]
```

Steuerung: Pfeile bewegen den Cursor, Z setzt X, der Computer antwortet automatisch, X startet neu. `python minimax_game.py`. Der Gegner hat im Test in keiner möglichen menschlichen Zugfolge verloren. Die KI ist rein lokal. Für größere Brettspiele wächst die Zahl der Zustände stark; verwende Tiefenbegrenzung, Bewertungsfunktionen, Alpha-Beta-Pruning und ein Zeitbudget. Prüfe die Rechenzeit auf Zielhardware, damit `update` nicht sichtbar blockiert. Ein zufällig ausgewählter suboptimaler Zug kann einen leichteren Schwierigkeitsgrad bilden.

Siehe [Tests](DE-Cartridge-Tests) für den vollständigen Suchtest.

## Vollständiges Beispiel: `minimax_game.py`

Datei: [examples/wiki/minimax_game.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/minimax_game.py)

```python
"""Tic-tac-toe with a deterministic minimax opponent, no online AI."""
from functools import lru_cache
LINES = ((0,1,2),(3,4,5),(6,7,8),(0,3,6),
         (1,4,7),(2,5,8),(0,4,8),(2,4,6))


def winner(board):
    for a,b,c in LINES:
        if board[a] and board[a] == board[b] == board[c]:
            return board[a]
    return 0


@lru_cache(maxsize=20000)
def minimax(board, turn):
    w = winner(board)
    if w or 0 not in board:
        return w
    scores = [minimax(board[:i]+(turn,)+board[i+1:], -turn)
              for i, v in enumerate(board) if v == 0]
    return max(scores) if turn == 1 else min(scores)


def best_move(board):
    choices = [i for i,v in enumerate(board) if not v]
    if winner(board) or not choices:
        return None
    return min(choices, key=lambda i:
               minimax(board[:i]+(-1,)+board[i+1:], 1))


board = (0,)*9
cursor = 0


def init():
    global board, cursor
    board, cursor = (0,)*9, 0


def update():
    import py16
    global board, cursor
    if py16.btnp('x'):
        init()
        return
    if winner(board) or 0 not in board:
        return
    if py16.btnp('left'): cursor = (cursor//3)*3 + (cursor-1)%3
    if py16.btnp('right'): cursor = (cursor//3)*3 + (cursor+1)%3
    if py16.btnp('up'): cursor = (cursor-3)%9
    if py16.btnp('down'): cursor = (cursor+3)%9
    if py16.btnp('z') and board[cursor] == 0:
        board = board[:cursor]+(1,)+board[cursor+1:]
        i = best_move(board)
        if i is not None:
            board = board[:i]+(-1,)+board[i+1:]


def draw():
    import py16
    py16.cls(0)
    for i, v in enumerate(board):
        x, y = 53+i%3*50, 24+i//3*50
        py16.rect(x, y, 48, 48, 10 if i == cursor else 5)
        if v == 1:
            py16.line(x+10,y+10,x+38,y+38,8)
            py16.line(x+38,y+10,x+10,y+38,8)
        elif v == -1:
            py16.circ(x+24,y+24,14,12)
    w = winner(board)
    msg = 'WIN' if w == 1 else 'LOSS' if w == -1 else 'DRAW' if 0 not in board else 'YOUR TURN'
    py16.text(msg, 53, 185, 7)
    py16.text('ARROWS: SELECT  Z: PLAY  X: RESET', 4, 208, 7)


if __name__ == '__main__':
    import py16
    py16.run(update, draw, init)
```

---

[Entwicklerwerkstatt](DE-Werkstatt)
