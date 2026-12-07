# Interrupt or listen: a five-second timer with an untimed option

By the PlayDrop team

A countdown can add tension or just pressure readers. Build both versions of the same line and check that they reach the same outcomes.

## What to build

Six-line chat with a neighbour. At line 3 the player sees Interrupt and Listen buttons and a 5-second bar. Interrupt gives a short reply and mood minus 1; Listen gives a longer reply with a hint and mood plus 1. Timeout counts as Listen. Mood starts at 0. A settings toggle, Untimed reading, hides the bar.

## Run the test

1. Click Interrupt at 2 seconds.
2. Restart and let the bar run out.
3. Turn Untimed reading on, reach line 3, wait 20 seconds, then click Listen.

## What a pass looks like

Interrupt stops the bar and ends with mood minus 1; the timeout ends with mood plus 1 and the hint. Untimed, line 3 waits indefinitely and gives the same results as the timed run. If the bar keeps running after a click, stop it on click. If untimed mode still auto-picks Listen after 5 seconds, the timeout check ignores the toggle.

## Try one change

Switch the toggle on while the bar shows 3 seconds. The bar should disappear and no auto-pick should happen later.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/design-a-conversation-game-with-an-interrupt-timer) · [Open the playable example](https://www.playdrop.ai/create/exercises/design-a-conversation-game-with-an-interrupt-timer.html#lang=en)

[077-design-a-conversation-game-with-an-interrupt-timer.mp4](077-design-a-conversation-game-with-an-interrupt-timer.mp4)
[077-design-a-conversation-game-with-an-interrupt-timer.vtt](077-design-a-conversation-game-with-an-interrupt-timer.vtt)
