# Laying out a six-by-six maze for a narrow browser window

By the PlayDrop team

A narrow browser window is a quick stand-in for a small laptop screen while you lay out a maze, though it is not a Chromebook. The question is how narrow it can get before the walls stop reading clearly.

## What to build

Six-by-six grid, tiles 48 CSS pixels (a 288 by 288 board), walls 4 px thick in a colour clearly distinct from the floor, exit tile marked. Put any restart button above the board. Page margins are 16 px on each side.

## Run the test

1. Resize to 1280 by 720, 800 by 600, then 360 by 640. At each size note scrollbars and whether all 36 tiles show.
2. Narrow the width in 20 px steps below 320 and note where the board first clips or scrolls.
3. At each size, check that neighbouring walls remain distinguishable.

## What a pass looks like

At 320 px wide the board plus margins just fits, so clipping should begin just below that. If it clips earlier, a fixed-width element or a scrollbar is eating space. If tiles shrink under 48 px, the scaling rule is overriding your minimum. Record the narrowest width where every tile and wall is readable.

## Try one change

Change the grid to eight by eight, a 384 px board. The same margins now need 416 px; decide whether to shrink tiles or allow scrolling, and write down which.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-browser-game-on-a-chromebook) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-browser-game-on-a-chromebook.html#lang=en)

[009-make-a-browser-game-on-a-chromebook.mp4](009-make-a-browser-game-on-a-chromebook.mp4)
