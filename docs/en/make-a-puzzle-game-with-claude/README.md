# One winning move, one illegal move: a first test for a Claude-built puzzle

By the PlayDrop team

When Claude builds a puzzle, check one winning sequence and one illegal move before asking for a second rule. If both pass, a later rule can be blamed fairly when something breaks.

## What to build

Prompt: 'Make a three-by-three grid, columns A to C, rows 1 to 3 from the top. A token starts on A3, a wall sits on B2, a star on C1. Each arrow-button tap moves the token one square. It never enters the wall. Reaching the star shows You win. Add nothing else.' Ask for a move counter.

## Run the test

1. Read the reply and confirm it adds no extra mechanics.
2. Play Up, Up, Right, Right and watch for You win.
3. Restart, press Up to reach A2, then press Right into the wall.
4. At A2, press Left.

## What a pass looks like

The token reaches C1 after move four and You win appears. The wall move leaves the token on A2 and the counter at 1; Left at the edge does the same, with no wrapping. If the token enters the wall or the counter rises, reply 'A blocked move changes nothing and does not count', then repeat the checks. Generated builds differ between runs.

## Try one change

Request one second rule, such as a second wall on C2, and rerun both checks before accepting it.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-puzzle-game-with-claude) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-puzzle-game-with-claude.html#lang=en)

[004-make-a-puzzle-game-with-claude.png](004-make-a-puzzle-game-with-claude.png)
