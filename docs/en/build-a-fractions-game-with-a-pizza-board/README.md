# Is half a pizza still half when the slices look different?

By the PlayDrop team

Accept every valid answer by comparing shaded area with the target, not slice count. Test two different cuts that both make one half.

## What to build

A round pizza cut into eight 45° sectors and a rectangular tray cut into four equal pieces. Target card: one half. Players shade pieces and press Check, which compares shaded area to total area.

## Run the test

1. Shade four of eight pizza slices and press Check.
2. Shade two of four tray pieces and press Check.
3. Shade two of eight pizza slices and press Check.

## What a pass looks like

The first two pass because each shaded area equals one half. The third fails, since it is one quarter. Compare by cross-multiplication (shaded times denominator against numerator times total) to avoid rounding errors. If a valid cut is rejected, the check is comparing slice counts.

## Try one change

Cut the tray unequally into 25%, 25% and 50% pieces. Shading the 50% piece alone must pass, which a count of pieces cannot detect.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/build-a-fractions-game-with-a-pizza-board) · [Open the playable example](https://www.playdrop.ai/create/exercises/build-a-fractions-game-with-a-pizza-board.html#lang=en)

[089-build-a-fractions-game-with-a-pizza-board.mp4](089-build-a-fractions-game-with-a-pizza-board.mp4)
