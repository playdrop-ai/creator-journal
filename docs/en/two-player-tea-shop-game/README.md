# Does a faster handoff raise completed orders in a two-player tea shop?

By the PlayDrop team

Change one delay and keep everything else fixed. Equal order counts are an answer too: they say the handoff is not your bottleneck.

## What to build

Player one (WASD) brews and player two (arrow keys) serves; both walk at 120 pixels per second. A shelf holds each cup for the handoff delay before it can be picked up. Orders arrive every 5 s from a fixed seed, brewing takes 4 s, a round lasts one minute.

## Run the test

1. Hold D and Left together and check that both players move.
2. Play one round with a 2 s handoff and record completed orders.
3. Play with a 1 s handoff and the same seed and record again.
4. Repeat each setting once more.

## What a pass looks like

Both settings use the same order list. If the totals differ by more than two runs of the same setting differ from each other, the handoff matters. If they match, look at brew time or walking distance. If the order lists differ, fix the seed before reading any total.

## Try one change

Keep the handoff at 2 s and shorten brewing instead, then compare. The larger change in completed orders points to the real bottleneck.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/two-player-tea-shop-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/two-player-tea-shop-game.html#lang=en)

[058-two-player-tea-shop-game.png](058-two-player-tea-shop-game.png)
