# One notebook flag, two mystery endings

By the PlayDrop team

A branching mystery can hang on one flag. If the name used to set it differs from the name used to read it, the good ending silently disappears.

## What to build

Three scenes: Dock (start), Ferry-keeper (witness) and Ending. At the Dock the player picks 'Inspect the boat shed' or 'Ask the baker'. Only the shed choice sets the notebook flag Rope Found. The ferry-keeper gives one answer if the flag is set and another if not, leading to Solved or Unsolved.

## Run the test

1. Play the shed route to the end.
2. Restart and play the baker route.
3. Without reloading the page, play the shed route, restart, then play the baker route again.

## What a pass looks like

The shed route shows the flag-aware answer and ends Solved; the baker route shows the default answer and ends Unsolved. If the shed route reaches Unsolved, compare the flag name where it is set and where it is checked (Rope Found against RopeFound). If the baker route after a shed run ends Solved, the flag is not cleared on restart.

## Try one change

Add a third choice, 'Check the ferry timetable', that sets nothing. It should end Unsolved, which also confirms the check reads the flag and not 'any choice made'.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/write-a-branching-mystery-with-two-endings) · [Open the playable example](https://www.playdrop.ai/create/exercises/write-a-branching-mystery-with-two-endings.html#lang=en)

[027-write-a-branching-mystery-with-two-endings.png](027-write-a-branching-mystery-with-two-endings.png)
