# One keyboard, two players: split the keys and test them together

By the PlayDrop team

Some keyboards cannot report certain key combinations at once, so a co-op split can fail only when both players press keys together. Log the held keys and decide from the log.

## What to build

The runner moves with the arrow keys (Player One). Player Two toggles three floor switches with Q, W and E. The door opens only when all three switches are on and the runner stands on the door tile. A debug line lists every key code currently held, read from event.code.

## Run the test

1. Press each key alone and confirm it registers.
2. Hold Right and Up, then add Q, W and E one at a time while watching the debug line.
3. Test the door three ways: two switches on with the runner at the door; three on with the runner away; three on with the runner at the door.

## What a pass looks like

The debug line lists all five codes. The door stays shut in the first two door cases and opens in the third. If a code drops from the list while the others are held, the keyboard is not reporting that combination, and no code change fixes it. Offer a remap screen that moves Player Two to another key cluster and rejects duplicates and arrow keys.

## Try one change

Hold Shift as well, as a run key would require, and repeat the chord test on your own laptop.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-co-op-game-on-one-keyboard) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-co-op-game-on-one-keyboard.html#lang=en)

[016-make-a-co-op-game-on-one-keyboard.png](016-make-a-co-op-game-on-one-keyboard.png)
