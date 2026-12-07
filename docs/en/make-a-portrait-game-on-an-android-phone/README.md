# Portrait catch game: keep score and basket through a rotation

By the PlayDrop team

Rotation should change how the round looks, not what is happening in it. Store game state apart from layout, then check score, lives and basket after turning the screen and turning it back.

## What to build

Portrait canvas about 360 by 640. A 72 px basket near the bottom is dragged by one thumb in the bottom quarter. One shape falls per second. A catch scores 1, a miss costs one of three lives, zero lives ends the round. Store basket x as 0 to 1 of canvas width.

## Run the test

1. Catch two shapes and miss one: score 2, lives 2.
2. While a shape is falling, rotate to landscape and back.
3. Log score, lives, basket x and the falling shape's position before and after.
4. Drag the basket to both edges.

## What a pass looks like

Score 2 and lives 2 survive, the basket stays inside the canvas, and the shape keeps falling from where it was. If the score resets, it lives in layout code. If the basket is off-screen, it was stored in pixels; use the 0 to 1 value and clamp it. Browser device emulation can stand in for rotation, so note which method you used.

## Try one change

Rotate while a finger is held on the drag zone. Handle the cancelled touch so the basket does not stay stuck at the last drag position.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-portrait-game-on-an-android-phone) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-portrait-game-on-an-android-phone.html#lang=en)

[035-make-a-portrait-game-on-an-android-phone.png](035-make-a-portrait-game-on-an-android-phone.png)
