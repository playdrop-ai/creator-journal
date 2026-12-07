# Pass-and-play drawing game: a handoff screen that hides the last answer

By the PlayDrop team

Passing a device hands over whatever is on screen. A cover screen has to replace the previous answer before the next player sees anything.

## What to build

Three rounds, two players alternating. The drawer sees a word, draws with one pen size for 45 seconds and taps Done. A full-screen cover reads 'Pass the device' with a Ready button. The guesser types one guess, then the sketch and answer appear. A matching guess scores 1.

## Run the test

1. Draw and tap Done; check the first frame of the cover.
2. On the guesser's screen, search the page for the answer text before the guess is submitted, with select-all or the element inspector.
3. Let the timer run out instead of tapping Done.
4. Play all three rounds.

## What a pass looks like

Done and timeout both go to the cover, the canvas locks at zero, and the answer is absent from the page until the guess is submitted. After round three a results screen shows scores. If the old answer flashes, hide it before switching screens. If it exists under an overlay, remove it rather than cover it.

## Try one change

Tap Ready twice quickly. The second tap must not skip the guess screen or submit an empty guess.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/build-a-pass-and-play-drawing-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/build-a-pass-and-play-drawing-game.html#lang=en)

[040-build-a-pass-and-play-drawing-game.png](040-build-a-pass-and-play-drawing-game.png)
