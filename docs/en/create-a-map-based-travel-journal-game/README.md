# Ferry first or lighthouse first: test both routes of a travel journal

By the PlayDrop team

Players choose their own route, so a journal and its lock must not depend on visit order. Check both orders and a repeat visit.

## What to build

A map with three stops: Ferry (clue 'departs 07:40'), Lighthouse (clue 'green lamp') and a locked Old Pier. Each clue goes into its own journal slot the first time it is found. Old Pier opens when both slots are filled.

## Run the test

1. Visit Ferry, then Lighthouse, then Old Pier.
2. Reset. Visit Lighthouse, then Ferry, then Old Pier.
3. Reset. Visit Ferry twice, then try Old Pier.

## What a pass looks like

Both orders produce the same two journal entries and open the pier. The double Ferry visit leaves one entry and the pier locked. If the pier opens after the double visit, the condition counts visits instead of distinct clues. If a clue appears twice, a second visit is not guarded.

## Try one change

Reload the page between the first and second stop. The first clue must still be in the journal; if it is gone, add saving.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/create-a-map-based-travel-journal-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/create-a-map-based-travel-journal-game.html#lang=en)

[049-create-a-map-based-travel-journal-game.png](049-create-a-map-based-travel-journal-game.png)
