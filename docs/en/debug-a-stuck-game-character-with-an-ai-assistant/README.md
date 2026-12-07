# A character stuck in a doorway: a repeatable repro and a one-change retest

By the PlayDrop team

Report a stuck character with start, input, expected and actual, then change exactly one value. If the fix goes wrong, you know which edit to revert.

## What to build

Room 400 by 300 px with a wall at x=200 and a gap spanning y 136 to 164 (28 px). The character is a 32 px square moving at 2 px per frame, starting at (40,150). Hold Right for 180 frames and log x each frame.

## Run the test

1. Run it. With x as the centre, it should freeze at 184 from frame 72.
2. Write the report: start (40,150), hold Right, expected x passes 216, actual stops at 184.
3. Give an assistant the report and ask for one change only: widen the gap to 48 px (y 126 to 174). Replay.
4. Start at y=100 and replay.

## What a pass looks like

After widening, x continues past 216 and stops only at the right wall, near 384. From y=100 the character still stops at 184, so the wall still blocks. If the second run passes through the wall, the assistant changed more than the gap; undo and redo one edit.

## Try one change

Set the gap to exactly 32 px. A body that fits with zero clearance may pass or snag depending on rounding, so widen it by a few pixels rather than relying on it.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/debug-a-stuck-game-character-with-an-ai-assistant) · [Open the playable example](https://www.playdrop.ai/create/exercises/debug-a-stuck-game-character-with-an-ai-assistant.html#lang=en)

[057-debug-a-stuck-game-character-with-an-ai-assistant.png](057-debug-a-stuck-game-character-with-an-ai-assistant.png)
