# Paired-door light beam: spotting the loop before you press play

By the PlayDrop team

Mirrors and doors are reversible, so a beam that loops can only come back to its own source. Build one loop and one solvable layout, and have the tracer tell them apart.

## What to build

Six-by-six grid, columns A to F, rows 1 to 6. Source A1 fires east. Door pair X at B1 and E1; the beam leaves the partner door in the same direction. Mirrors turn it south at F1, west at F3 and north at A3. Pair Y at B5 and E5, target at D5. Second layout: pair X at B6 and E6, mirrors at D1 (south) and D4 (east), target at F4.

## Run the test

1. Trace the loop layout with a cap of 144 steps (36 cells times 4 directions), stopping if the beam reaches the source.
2. Trace the second layout.
3. Delete the mirror at A3 in the loop layout and trace again.

## What a pass looks like

Loop layout: B1, E1, F1, F2, F3, E3, D3, C3, B3, A3, A2, then the source; report 'loop' with the target dark. Second layout: two turns, D1 and D4, light F4. Without A3's mirror the beam exits the grid, reported as 'exits', not 'loop'. If the tracer never ends, the cap or source check is missing.

## Try one change

Move the target onto the loop path at D3. The beam should light it before the loop is declared, so check that target hits are processed before the loop test.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/paired-door-light-beam-puzzle) · [Open the playable example](https://www.playdrop.ai/create/exercises/paired-door-light-beam-puzzle.html#lang=en)

[106-paired-door-light-beam-puzzle.png](106-paired-door-light-beam-puzzle.png)
