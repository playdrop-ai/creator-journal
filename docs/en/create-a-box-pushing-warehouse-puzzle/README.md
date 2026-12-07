# One moved goal makes a push-only warehouse puzzle impossible

By the PlayDrop team

A push-only rule makes some goals unreachable for a reason you can state in one sentence: a box on row 1 can never be pushed down. Test the move rule and the level design separately, so a rejected legal push is not mistaken for a bad level.

## What to build

Five-by-five board, columns A to E, rows 1 to 5 from the top. Player on A1, box on B1. Walking into the box pushes it one tile if the landing tile is on the board. There is no pulling.

## Run the test

1. With the goal on E1, press Right three times.
2. Move the goal to E2 and look for a win, by hand or with a breadth-first search over (player, box) states.
3. Put the box on E1, the player on D1, and press Right.

## What a pass looks like

E1 wins in exactly three moves, with the player ending on D1. E2 has no winning sequence. The off-board push changes nothing. If E1 fails, the rule rejects a legal push. If E2 ever wins, look for a pull, a teleport, or a downward push made by a player who is not above the box.

## Try one change

Start the box on B2 with the goal on E2. Down, then Right three times wins in four moves, which shows the box's row, not the goal square, caused the failure.

## Runnable fixture

```python
from collections import deque

DIRECTIONS = {'Left': (-1,0), 'Right': (1,0), 'Up': (0,-1), 'Down': (0,1)}


def in_bounds(tile):
    return all(0 <= coordinate < 5 for coordinate in tile)


def adjacent(tile, delta):
    return (tile[0] + delta[0], tile[1] + delta[1])


def move(state, delta):
    player, box = state
    target = adjacent(player, delta)
    if not in_bounds(target):
        return None
    if target != box:
        return target, box
    landing = adjacent(box, delta)
    return (target, landing) if in_bounds(landing) else None


def shortest_plan(goal):
    start = ((0, 0), (1, 0))  # A1, B1
    seen = {start}
    queue = deque([(start, ())])
    while queue:
        state, plan = queue.popleft()
        if state[1] == goal:
            return plan
        for key, delta in DIRECTIONS.items():
            next_state = move(state, delta)
            if next_state is not None and next_state not in seen:
                seen.add(next_state)
                queue.append((next_state, plan + (key,)))
    return None


assert shortest_plan((4, 0)) == ('Right', 'Right', 'Right')  # E1
assert shortest_plan((4, 1)) is None                        # E2
assert move(((0, 0), (1, 0)), (0, -1)) is None             # rejected, no mutation
assert move(((3, 0), (4, 0)), (1, 0)) is None              # box would leave board
print('E1:', *shortest_plan((4, 0)))
print('E2: unreachable under push-only rules')
```

Observed output for this fixture: `E1: Right Right Right`, `E2: unreachable under push-only rules`.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/create-a-box-pushing-warehouse-puzzle) · [Open the playable example](https://www.playdrop.ai/create/exercises/create-a-box-pushing-warehouse-puzzle.html#lang=en)

[001-create-a-box-pushing-warehouse-puzzle.png](001-create-a-box-pushing-warehouse-puzzle.png)
