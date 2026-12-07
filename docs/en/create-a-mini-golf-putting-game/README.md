# Mini golf: the same putt over a left slope and a right slope

By the PlayDrop team

A slope is only a mechanic if the same shot ends somewhere visibly different. Put one fixed putt over each slope, then check that a miss stays where it stopped.

## What to build

Overhead green 400 px wide and 600 px tall, tee at (200,540), cup at (200,150). Dragging backward shows an aim line; a 120 px drag is full power, crossing about three quarters of the green. A slope patch spans y 300 to 400 and pushes the ball sideways, left in one run and right in the next.

## Run the test

1. Putt straight up with a 90 px drag on a flat green and mark where the ball stops.
2. Repeat the same drag over the left slope, then over the right slope.
3. After a miss, drag again without pressing reset.

## What a pass looks like

The flat putt stops near x=200, the left slope ends at a smaller x and the right slope at a larger x by a similar amount. The second drag starts from the resting spot and adds one stroke; the ball does not return to the tee. If both slopes land together, the patch misses the path or the push is too weak.

## Try one change

Stop a ball inside a slope patch. Decide whether a slow ball keeps creeping, add a rest threshold so it settles, and test that it does.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/create-a-mini-golf-putting-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/create-a-mini-golf-putting-game.html#lang=en)

[041-create-a-mini-golf-putting-game.png](041-create-a-mini-golf-putting-game.png)
