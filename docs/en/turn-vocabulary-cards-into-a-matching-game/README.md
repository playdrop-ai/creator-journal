# Picture matching: what should a wrong pair reset?

By the PlayDrop team

A mistake should cost the player only the two cards involved. Check that earlier matches stay locked.

## What to build

Six word cards (boat, key, moon, shell, cup, tree) and six original drawings. The player taps a word, then a picture. Correct pairs lock. A wrong pair shakes and deselects after 1 second and adds one to a mistake counter.

## Run the test

1. Match boat to its drawing.
2. Tap moon, then the cup drawing.
3. Tap the locked boat card.
4. Wait one second and match moon correctly.

## What a pass looks like

Boat stays locked throughout. Moon and the cup drawing shake and deselect after 1 second, and mistakes show 1. Tapping the locked boat card does nothing and is not a mistake. If the whole board resets, limit the reset to the two chosen cards. If a card stays selected, check the deselect timer.

## Try one change

Tap moon, then a wrong picture, then another picture during the shake. Decide whether that input is ignored or queued, and apply the same rule to every card.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/turn-vocabulary-cards-into-a-matching-game) · [Open the playable example](https://www.playdrop.ai/create/exercises/turn-vocabulary-cards-into-a-matching-game.html#lang=en)

[099-turn-vocabulary-cards-into-a-matching-game.mp4](099-turn-vocabulary-cards-into-a-matching-game.mp4)
[099-turn-vocabulary-cards-into-a-matching-game.vtt](099-turn-vocabulary-cards-into-a-matching-game.vtt)
