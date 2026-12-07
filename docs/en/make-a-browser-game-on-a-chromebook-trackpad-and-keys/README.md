# Testing keyboard and trackpad input on the same maze

By the PlayDrop team

A maze that accepts arrow keys and trackpad clicks has two input paths into one movement rule. Check that both produce identical moves, and that clicks outside the rule do nothing.

## What to build

Six-by-six maze, 48 px tiles, start top-left, exit bottom-right, walls arranged so the shortest route is 14 moves. A click moves the player only onto an orthogonally adjacent open tile. Log each move as a tile coordinate.

## Run the test

1. Solve with arrow keys only and save the log.
2. Reload and solve with clicks on adjacent tiles only; save that log.
3. Click a tile two steps away, a diagonal tile, a wall tile and the player's own tile.

## What a pass looks like

Both logs list the same 14 positions, and the four invalid clicks add no entries. If clicks miss near tile edges, the hit area is smaller than the tile; enlarge it to the full 48 px square. If the logs differ, the two paths use separate movement code; route both through one move function.

## Try one change

Click and drag across three tiles in one gesture. Decide whether that is one move, three moves or ignored, write the rule down, and confirm keys obey the same rule.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-browser-game-on-a-chromebook) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-browser-game-on-a-chromebook.html#lang=en)

[026-make-a-browser-game-on-a-chromebook.png](026-make-a-browser-game-on-a-chromebook.png)
