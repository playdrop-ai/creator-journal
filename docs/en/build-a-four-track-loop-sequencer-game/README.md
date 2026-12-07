# Changing tempo in a 16-step sequencer without skipping a step

By the PlayDrop team

A tempo change should alter the length of the next step, not restart the loop. If sound and playhead run on separate timers, they can drift apart.

## What to build

Four rows of 16 steps. Kick on 1, 5, 9, 13; hat on 3, 7, 11, 15; first melody row on 1, 4, 9, 12; second melody row empty. Step length is 60 / BPM / 4: 0.1875 s at 80 BPM and 0.125 s at 120 BPM. Log step index and scheduled time for every step.

## Run the test

1. Play two loops at 80 BPM.
2. During step 6 of the third loop, switch to 120 BPM.
3. Compare the highlighted step with the step that sounds.
4. Press clear.

## What a pass looks like

Indices run 1 to 16 and wrap with none skipped or repeated. Gaps are 0.1875 s before the change and 0.125 s after, with no extra gap at the switch. After clear, the loop is silent and no step stays lit. If a step doubles or vanishes, a second timer started on the tempo change; keep one next-step time and recompute only the length.

## Try one change

Change the tempo exactly at the wrap from step 16 to step 1, where a restart bug is easiest to hide.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/build-a-four-track-loop-sequencer-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/build-a-four-track-loop-sequencer-game.html#lang=en)

[031-build-a-four-track-loop-sequencer-game.png](031-build-a-four-track-loop-sequencer-game.png)
