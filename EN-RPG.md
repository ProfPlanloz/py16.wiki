[Deutsch](DE-Rollenspiel) · [English](EN-RPG) · [Wiki / Home](Home)

# Tutorial: RPG with map layers

A small exploration game: collect three coins using the arrow keys and reach the door at the lower right. Z restarts. A wall with an opening forces a detour. Four layers separate ground, walls, decoration and foreground; coins and player are drawn separately.

## Layers and coordinates

Ground is layer 0, collisions are on layer 1, decoration is layer 2 and foreground is layer 3. A flag is only a data bit. The game checks the collision layer itself. Layer 3 renders after the character and may cover it.


## Complete code

Save the code as `layered_rpg.py`, or download the finished file via the link directly above the code. Run `python layered_rpg.py`.

File: [examples/wiki/layered_rpg.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/layered_rpg.py)

```python
import py16
x = y = 0
coins = []
won = False

def init():
    global x, y, coins, won
    x, y, coins, won = 16, 16, [(48, 48), (176, 48), (184, 176)], False
    for layer in range(4):
        py16.mclear(layer)
    for sid, color in [(1, 3), (2, 5), (3, 11), (4, 4)]:
        for j in range(8):
            for i in range(8):
                py16.sset(sid*8+i, j, color)
    py16.fset(2, 0, True)
    for ty in range(28):
        for tx in range(32):
            py16.mset(tx, ty, 1, layer=0)
            if tx in (0, 31) or ty in (0, 27) or (tx == 15 and ty not in range(12, 16)):
                py16.mset(tx, ty, 2, layer=1)
            elif (tx+ty)%19 == 0:
                py16.mset(tx, ty, 3, layer=2)
    for tx in range(22, 27):
        py16.mset(tx, 15, 4, layer=3)

def blocked(nx, ny):
    for px in (nx, nx+7):
        for py in (ny, ny+7):
            if not (0 <= px < 256 and 0 <= py < 224):
                return True
            if py16.fget(py16.mget(px//8, py//8, layer=1), 0):
                return True
    return False

def update():
    global x, y, won
    if py16.btnp('z'):
        init()
    if won:
        return
    dx = py16.btn('right')-py16.btn('left')
    dy = py16.btn('down')-py16.btn('up')
    if not blocked(x+dx, y):
        x += dx
    if not blocked(x, y+dy):
        y += dy
    for c in coins[:]:
        if abs(x-c[0]) < 8 and abs(y-c[1]) < 8:
            coins.remove(c)
    won = not coins and abs(x-232)<8 and abs(y-200)<8

def draw():
    py16.cls(0)
    for layer in (0, 1, 2):
        py16.draw_map(0, 0, 0, 0, 32, 28, layer=layer)
    for cx, cy in coins:
        py16.circfill(cx+4, cy+4, 3, 10)
    py16.rectfill(232, 200, 8, 8, 11 if not coins else 8)
    py16.rectfill(x, y, 8, 8, 12)
    py16.draw_map(0, 0, 0, 0, 32, 28, layer=3)
    py16.rectfill(0, 0, 80, 8, 0)
    py16.text('COINS: '+str(3-len(coins))+'/3', 2, 1)
    if won:
        py16.text('YOU WIN - Z', 100, 100)

if __name__ == '__main__':
    py16.run(update, draw, init)
```

## Extensions

Place NPCs in Object Studio, import metadata and use the same world coordinates. Add dialogue, inventory and level transitions. [Studio objects](EN-Studio-Objects-Tracks) · [Game state](EN-Game-State).
