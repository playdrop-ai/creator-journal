# Cut one mechanic from a one-room courier prototype and check the round

By the PlayDrop team

Cutting a mechanic late in a jam only works if start, failure and finish do not depend on it. Remove the jump and see whether the room still plays as a complete loop.

## What to build

One room, 16 by 9 tiles. The courier moves 4 tiles per second. Parcel at tile (3,4), drop zone at (14,4), two patrolling hazards crossing columns 8 and 11, a jump key and a 45-second timer. Messages: 'Go' on start, 'Time is up' on failure, 'Delivered' on finish.

## Run the test

1. Play with the jump key and trigger all three messages: start, a timeout with the parcel undelivered, and a delivery.
2. Unbind jump and flatten the hazards into ground-level patrols with at least a two-tile opening between them.
3. Return to the start screen and trigger all three outcomes again.

## What a pass looks like

All three messages still appear and the start text mentions no jump. Delivery needs only about 11 tiles of walking, well inside 45 seconds. If the round is impossible, widen the openings or slow the patrols. If the jump key still does something, the binding survived the cut.

## Try one change

Shorten the timer to 15 seconds. Failure should still be reachable by waiting and delivery by playing; if testers cannot lose, lengthen the route.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-game-jam-prototype-in-a-single-room) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-game-jam-prototype-in-a-single-room.html#lang=en)

[003-make-a-game-jam-prototype-in-a-single-room.png](003-make-a-game-jam-prototype-in-a-single-room.png)
