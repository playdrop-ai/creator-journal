# Sailing upwind: show heading and speed, then test the tack

By the PlayDrop team

A boat cannot sail straight at the wind, so a finish dead upwind needs a zigzag. Show heading and speed side by side, or a stalled boat looks like a bug.

## What to build

Wind from the north (0°). No drive within 45° of the wind; at 50° off the wind, speed is 3 units per second (a design value). Boat at (0,0), buoy at (0,100), finish radius 5. The HUD shows heading and speed, plus 'In the no-go zone' whenever speed is 0 inside the cone.

## Run the test

1. Hold heading 0° for five seconds and read the HUD.
2. Script heading 50° for 77.8 units of path, then heading 310° for 77.8 units.
3. Check whether the finish triggers and how long it took.

## What a pass looks like

Heading 0° gives speed 0 and the no-go message. Each tack leg gains about 50 north and about 60 sideways, the drift cancels, and the boat ends near (0,100) in roughly 52 seconds, inside a 90-second limit. If the boat stalls on a leg, the cone test is catching 50°; if it ends far off course, check that headings are measured from north.

## Try one change

Make the wind come from 15° and rerun. The cone turns with it: heading 0° is 15° off and still stalls, heading 80° is 65° off and drives. Rederive the tack headings as 65° and 325°.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/build-a-weather-driven-sailing-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/build-a-weather-driven-sailing-game.html#lang=en)

[002-build-a-weather-driven-sailing-game.png](002-build-a-weather-driven-sailing-game.png)
