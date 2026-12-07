# Three-lane swipe runner: a clear lane must also be reachable

By the PlayDrop team

An open lane only counts if one swipe can reach it before the row arrives. Check generated rows for blocked lanes, then replay one fixed row with an early and a late swipe.

## What to build

Three lanes, runner starts in the middle. Swipe threshold 40 px; one swipe changes one lane over 0.1 s; swiping at an edge does nothing. A row spawns every 1.2 s with one blocked lane and coins in the other two.

## Run the test

1. Generate 50 rows and count the blocked lanes in each.
2. Use a fixed row blocking the middle lane and swipe left 0.5 s before it arrives.
3. Replay it, swiping left 0.05 s before arrival.
4. Drag 30 px, then 45 px.

## What a pass looks like

Every generated row has exactly one blocked lane; reject any with two or three. The 0.5 s swipe survives. The 0.05 s swipe hits, because only half of the 0.1 s lane change is done. A 30 px drag does nothing and 45 px moves one lane. If both swipes survive, collision is reading the target lane instead of the current position.

## Try one change

Shorten the spawn interval to 0.2 s. Two forced lane changes need 0.2 s in total, so find the spacing where your checker must start flagging row pairs.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-three-lane-swipe-runner) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-three-lane-swipe-runner.html#lang=en)

[021-make-a-three-lane-swipe-runner.mp4](021-make-a-three-lane-swipe-runner.mp4)
[021-make-a-three-lane-swipe-runner.vtt](021-make-a-three-lane-swipe-runner.vtt)
