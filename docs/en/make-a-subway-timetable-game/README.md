# Two trains, one track: which timetable change clears the conflict?

By the PlayDrop team

A conflict warning should come from time overlap on the shared track. Test the boundary and the fix with exact minutes.

## What to build

One shared track. Train A leaves at minute 0 and Train B at minute 2; each occupies the track for six minutes, treated as the half-open interval from start up to but not including end. The conflict warning shows while the intervals overlap.

## Run the test

1. Display A as 0 to 6 and B as 2 to 8.
2. Watch the warning from minute 0 to 8.
3. Add a passing stop where B waits until A leaves.
4. Without the stop, set B's departure to 5.9, then to 6.0.

## What a pass looks like

The warning is on from minute 2 to 6 and off otherwise. With the passing stop, B enters at 6, occupies 6 to 12, and the warning never shows. A departure at 5.9 warns; 6.0 does not. If the warning stays after the wait, B still enters at minute 2. If it flickers at minute 6, the comparison treats touching intervals as overlapping.

## Try one change

Make A's trip eight minutes. The passing stop should now hold B until minute 8, computed from A's end rather than hardcoded as four minutes.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-subway-timetable-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-subway-timetable-game.html#lang=en)

[105-make-a-subway-timetable-game.png](105-make-a-subway-timetable-game.png)
