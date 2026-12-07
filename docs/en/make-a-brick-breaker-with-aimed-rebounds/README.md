# One ball, three paddle zones: which rebound should the next brick use?

By the PlayDrop team

Split the paddle into zones and drop the same ball on each. If the three rebounds do not land in three different places, the zones are decoration.

## What to build

Playfield 600 px wide. Paddle 120 px wide spanning x 240 to 360, top at y=560, in three 40 px zones. Left sends the ball up-left at 45°, centre straight up, right up-right at 45°, at constant 300 px per second. Mark where the ball crosses y=360.

## Run the test

1. Drop the ball straight down onto x=260, the left zone's centre.
2. Repeat at x=300 and x=340.
3. Check the ball's speed after each bounce.

## What a pass looks like

Marks appear at x=60, 300 and 540, and speed stays 300. If two marks overlap, the zone boundaries or angle table are wrong. If the ball sticks, lift it above the paddle after each bounce.

## Try one change

Replace the zones with one continuous rule: angle equals 45° times offset from centre divided by 60 px. Compare hits at x=279 and x=281; zones jump from 45° to straight up, the continuous rule barely moves. Choose by what your brick layout needs.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-brick-breaker-with-aimed-rebounds) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-brick-breaker-with-aimed-rebounds.html#lang=en)

[065-make-a-brick-breaker-with-aimed-rebounds.mp4](065-make-a-brick-breaker-with-aimed-rebounds.mp4)
