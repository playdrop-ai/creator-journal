# Grass, mud and one unreachable tile on a hex grid

By the PlayDrop team

With a fixed movement budget, terrain cost decides which routes exist. Put a mud route beside a grass detour and see what happens as mud gets more expensive.

## What to build

Seven-by-seven hex grid, one unit with 5 movement points. Grass costs 1, mud costs 2, labelled on each tile. Target T is three tiles away across two mud tiles and one grass tile; a four-tile all-grass detour also reaches T. A mud tile U sits just beyond T.

## Run the test

1. Highlight the reachable tiles.
2. Move to T by the direct route and note the remaining points; reset and use the detour.
3. Try to tap U.
4. Set mud to 3 and highlight again.

## What a pass looks like

T is highlighted. The direct route costs 5 and leaves 0; the detour costs 4 and leaves 1. U costs at least 6, so it stays unhighlighted and untappable. With mud at 3, the direct route costs 7 and only the detour remains. If U highlights, costs are counted per tile instead of per terrain. If the unit enters U anyway, the move rule disagrees with the highlight.

## Try one change

At mud cost 3 the direct route is a trap. Give it a reason to exist, such as a pickup on the second mud tile, then judge whether a one-point saving is worth the choice.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/create-a-hex-grid-tactics-prototype) · [Open the playable example](https://www.playdrop.ai/create/exercises/create-a-hex-grid-tactics-prototype.html#lang=en)

[090-create-a-hex-grid-tactics-prototype.mp4](090-create-a-hex-grid-tactics-prototype.mp4)
