# A five-by-five lighthouse nonogram that solves by logic alone

By the PlayDrop team

A nonogram is fair when every square is forced by the clues. Derive the clues for a tiny picture, then solve it without guessing.

## What to build

Five-by-five grid with tap-to-fill. Lighthouse rows from the top hold 1, 3, 1, 3 and 5 centred squares. Row clues: 1, 3, 1, 3, 5. Column clues: 1, '1 2', 5, '1 2', 1.

## Run the test

1. Draw the picture and compare the generated clues with the setup.
2. Solve from a blank grid, starting with row 5 and column C, the two clues of 5.
3. Hand the blank puzzle to another person and ask them to note any square they had to guess.

## What a pass looks like

Column A's clue of 1 is spent on A5, so A1 to A4 are empty, and the same holds for column E. Row 1 has only C1, so columns B and D place their 1 on row 2. No square needs guessing. If someone had to guess, two pictures share these clues; change one square and recount.

## Try one change

Remove the top square so row 1 is empty and column C reads 4. Check that the empty row displays as 0 or blank and that the solution is still unique.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-nonogram-from-a-tiny-picture) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-nonogram-from-a-tiny-picture.html#lang=en)

[050-make-a-nonogram-from-a-tiny-picture.png](050-make-a-nonogram-from-a-tiny-picture.png)
