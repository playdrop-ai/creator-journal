# Repeated letters in a word-deduction game: score greens first

By the PlayDrop team

Two circles in the guess and one in the answer: only one can be marked. Score exact matches first, then spend the remaining letter count on yellows.

## What to build

Force the secret word to CLOUD (add it to a ten-word daily list for testing). Six guesses; tiles are green, yellow or gray. Score in two passes: greens first, then yellow only while an unused copy of the letter remains.

## Run the test

1. Guess FLOOR and expect gray, green, green, gray, gray.
2. Guess ROBOT and expect gray, yellow, gray, gray, gray.
3. Change the secret to ABODE and guess ROOMS.

## What a pass looks like

FLOOR's second O is gray because CLOUD has one O and the green on position three claimed it. ROBOT's first O takes that copy as yellow, so its second O is gray. ROOMS against ABODE gives gray, gray, green, gray, gray. If position two turns yellow, yellows are scored before greens; if ROBOT's second O is yellow, the count is not reduced.

## Try one change

Set the secret to FLOOR and guess ROBOT. With two Os available, expect yellow, yellow, gray, green, gray: one O is green and the other yellow.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/design-a-daily-word-deduction-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/design-a-daily-word-deduction-game.html#lang=en)

[025-design-a-daily-word-deduction-game.png](025-design-a-daily-word-deduction-game.png)
