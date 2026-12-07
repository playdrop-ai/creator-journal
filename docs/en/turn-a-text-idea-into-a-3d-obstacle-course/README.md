# Doorway clearance in a 3D obstacle course: test it from the player camera

By the PlayDrop team

A doorway that looks wide from the camera can still snag a collider. Write the dimensions into the brief, build them exactly, then walk through at known offsets.

## What to build

Brief: third-person camera 4 m behind and 2 m above a 1 m wide capsule, a 3 m wide corridor with one turn, a 1.5 m doorway, a finish pad, arrow keys. The doorway leaves 0.25 m of clearance on each side.

## Run the test

1. Look at the first turn from the player camera; the corner should be visible before you reach it.
2. Walk through the doorway centred, then 0.2 m off centre, then 0.3 m off centre.
3. Widen the doorway to 2 m and repeat the 0.3 m run.

## What a pass looks like

The centred and 0.2 m runs pass. The 0.3 m run catches the frame, since it needs 0.3 m and only 0.25 m exists. At 2 m, with 0.5 m each side, all three pass. If the centred run snags, the collider is wider than the visible body; fix that before widening. If a wall hides the corner, raise or pull back the camera.

## Try one change

Make the character 1.2 m wide. The 1.5 m doorway then leaves 0.15 m per side; predict which offsets pass, then test.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/turn-a-text-idea-into-a-3d-obstacle-course) · [Open the playable example](https://www.playdrop.ai/create/exercises/turn-a-text-idea-into-a-3d-obstacle-course.html#lang=en)

[051-turn-a-text-idea-into-a-3d-obstacle-course.png](051-turn-a-text-idea-into-a-3d-obstacle-course.png)
