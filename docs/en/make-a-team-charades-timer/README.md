# Charades timer: what does the next team see after a pass?

By the PlayDrop team

Turn state should reset every turn while team scores persist. Trace two turns on a ten-card deck to check the next team's first clue and pass count.

## What to build

Clue cards P1 to P10, teams A and B, 60-second turns, giver order A1, B1, A2. Correct adds a point, Pass adds a pass only, and the deck advances on correct, pass and timer expiry. Turn 1 (A1): P1 correct, P2 pass, P3 correct, timer ends on P4. Turn 2 (B1): P5 correct, P6 pass, P7 pass, P8 correct, timer ends on P9.

## Run the test

1. Play turn 1 and check the summary: 2 correct, 1 pass.
2. Start turn 2 and read the first clue and the pass counter.
3. Finish turn 2 and start turn 3.

## What a pass looks like

Turn 2 opens on P5 with 0 passes. Turn 3 opens on P10 with 0 passes and giver A2, while Team A's 2 points and both summaries remain. If turn 2 opens on P4, the timer-expiry path forgot to advance the deck. If the pass counter starts at 1, it is shared across teams.

## Try one change

End a turn on the last card in the deck, then start the next one. Decide whether to reshuffle, and prevent an immediate repeat of the clue just seen.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-team-charades-timer) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-team-charades-timer.html#lang=en)

[084-make-a-team-charades-timer.png](084-make-a-team-charades-timer.png)
