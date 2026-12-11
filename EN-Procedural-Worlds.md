[Deutsch](DE-Prozedurale-Welten) · [English](EN-Procedural-Worlds) · [Wiki / Home](Home)

# Procedural worlds and map generation

A seed makes worlds reproducible. `random.Random(seed)` is separate from the global generator. This example creates a playable maze of walls (1) and paths (0) without external assets.

## Algorithm: iterative depth-first maze

1. Fill an odd-sized grid with walls and open `(1,1)`.
2. Put that cell on a stack. Randomly select an unopened neighboring cell two steps away.
3. Open the intervening wall and target cell, then push the target.
4. If there are no unvisited neighbors, pop the stack. Repeat until empty.

Outer walls remain closed. All open cells are connected; the exit `(W-2,H-2)` is reachable. A 31×25 grid of 8-pixel tiles fits on the PY16 display. Arrow keys move one cell per press; Z generates the next seed. The example draws rectangles; for larger worlds create a wall sprite, populate the map with `mset` and render only the visible area using `draw_map`. Observe the 128×128-cell limit per native layer.

## Quality and extensions

20 seeds were checked for reproducibility, closed boundaries and reachability of all open cells. Adding rooms, doors and keys requires additional reachability rules. Save the seed and generator version for reproducible old saves. A different algorithm or Python version may change the random sequence. For stable long-term saves, also store the generated grid.

Run `python procedural_maze.py` with PY16 installed. See [sprites, maps and flags](EN-API-Sprites-Maps).

## Complete example: `procedural_maze.py`

File: [examples/wiki/procedural_maze.py](https://github.com/ProfPlanloz/py16/blob/main/examples/wiki/procedural_maze.py)

```python
"""Deterministic depth-first maze, playable with the arrow keys."""
import random
W, H = 31, 25
START, EXIT = (1, 1), (W-2, H-2)


def generate(seed):
    rng = random.Random(seed)
    grid = [[1]*W for _ in range(H)]
    stack = [START]
    grid[1][1] = 0
    while stack:
        x, y = stack[-1]
        choices = [(x+dx, y+dy) for dx, dy in
                   ((2,0),(-2,0),(0,2),(0,-2))
                   if 0 < x+dx < W-1 and 0 < y+dy < H-1
                   and grid[y+dy][x+dx] == 1]
        if not choices:
            stack.pop()
            continue
        nx, ny = rng.choice(choices)
        grid[(y+ny)//2][(x+nx)//2] = 0
        grid[ny][nx] = 0
        stack.append((nx, ny))
    return grid


seed = 42
grid = generate(seed)
player = START
won = False


def init():
    global grid, player, won
    grid, player, won = generate(seed), START, False


def update():
    import py16
    global player, seed, won
    if py16.btnp('z'):
        seed += 1
        init()
        return
    if won:
        return
    x, y = player
    for key, dx, dy in [('left',-1,0), ('right',1,0),
                        ('up',0,-1), ('down',0,1)]:
        if py16.btnp(key):
            nx, ny = x+dx, y+dy
            if 0 <= nx < W and 0 <= ny < H and grid[ny][nx] == 0:
                player = nx, ny
            break
    won = player == EXIT


def draw():
    import py16
    py16.cls(0)
    for y, row in enumerate(grid):
        for x, tile in enumerate(row):
            if tile:
                py16.rectfill(4+x*8, 4+y*8, 8, 8, 5)
    py16.rectfill(4+EXIT[0]*8, 4+EXIT[1]*8, 8, 8, 11)
    py16.rectfill(5+player[0]*8, 5+player[1]*8, 6, 6, 8)
    py16.text('WIN! Z: NEW' if won else f'SEED {seed}  Z: NEW', 4, 212, 7)


if __name__ == '__main__':
    import py16
    py16.run(update, draw, init)
```

---

[Developer workshop](EN-Workshop)
