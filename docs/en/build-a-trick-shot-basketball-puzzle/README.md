# Testing a bank-shot puzzle: one exact bounce, same start every retry

By the PlayDrop team

A trick shot counts only if the ball touches the wall once, and a wall contact lasts several frames. Count contacts, not frames, then make retry change one variable.

## What to build

Side-view basketball puzzle: ball at left, solid wall at right, hoop behind a blocker so a direct shot cannot score. Angle control from 20° to 70° at fixed power. Tune power until 35° falls short, 50° scores after one bounce and 60° flies past. Show a bounce counter.

## Run the test

1. Shoot 35°, 50° and 60° and note each outcome and bounce count.
2. After the 60° shot, press retry.
3. Check ball position, velocity and selected angle.

## What a pass looks like

35° falls short, 50° scores with exactly one bounce, 60° passes the hoop. Retry puts the ball on its exact start with zero velocity and keeps 60°. If the 50° shot shows 3 bounces, the counter increments per frame; count once per contact and reset when the ball separates from the wall. If the ball passes through the wall, make it solid.

## Try one change

Sweep 20° to 70° in 5° steps. If more than two adjacent angles score, shrink the hoop; if none do, widen it.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/build-a-trick-shot-basketball-puzzle) · [Open the playable example](https://www.playdrop.ai/create/exercises/build-a-trick-shot-basketball-puzzle.html#lang=en)

[083-build-a-trick-shot-basketball-puzzle.png](083-build-a-trick-shot-basketball-puzzle.png)
