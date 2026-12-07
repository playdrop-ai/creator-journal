# Two timers, one kitchen: can the overcooked order still be saved?

By the PlayDrop team

A recovery window only creates a dilemma if rescuing the ruined order costs time the other order needs. Fix the arithmetic first, then watch which order testers serve.

## What to build

One cook, one pan, no walking time. Order A is overcooked and recoverable: 5 s of pan-scraping plus 3 s to plate. Order B is correct but unplated: chop 3 s, cook 8 s, plate 3 s. A expires at 20 s, B at 30 s. Both arrive at 0 s.

## Run the test

1. Serve B first, then rescue A.
2. Reset, rescue A first, then make B.
3. Let a new tester play without explanation and note which order they start.

## What a pass looks like

B first finishes at 14 s, and A's rescue would end at 22 s, so A has expired at 20 s. A first finishes A at 8 s and B at 22 s, so both are served. If every order saves both, the recovery is too cheap; if none does, too costly. If testers always start with B and lose A, show A's countdown so the cost is visible.

## Try one change

If the scrape feels unfair, make it 7 s. To force a real trade-off, shorten B's timer to 21 s: either order now loses exactly one order.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/design-a-timed-recipe-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/design-a-timed-recipe-game.html#lang=en)

[008-design-a-timed-recipe-game.mp4](008-design-a-timed-recipe-game.mp4)
