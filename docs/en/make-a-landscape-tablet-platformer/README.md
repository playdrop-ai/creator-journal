# Draw your two touch zones before you draw the level

By the PlayDrop team

On a tablet your thumbs cover part of the screen, so reserve their space first. Rotating mid-jump then shows whether the level and controls are tied to pixels.

## What to build

Landscape 1024 by 768 viewport. A move zone (left and right) and a jump zone each take the bottom 12% of the height, anchored to the bottom corners. Course above: three platforms and one 80 px gap, a 40 px avatar, a jump range of about 120 px (design value), an exit flag.

## Run the test

1. Mark the zones and confirm thumbs never cover the avatar, the gap or the flag.
2. Jump the gap in landscape.
3. Jump again, rotating to portrait while the avatar is in the air.

## What a pass looks like

Both jumps land on the same platform. After rotation, avatar, platforms, flag and both zones are fully visible, with the zones back at the bottom corners. If a zone leaves the screen, anchor it to the bottom edge. If the arc changes, physics is using screen pixels instead of world units. Device emulation or a real tablet both work; note which.

## Try one change

Instead of supporting portrait, pause and show a 'rotate your device' message. Check that the avatar resumes with the same position and velocity.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/make-a-landscape-tablet-platformer) · [Open the playable example](https://www.playdrop.ai/create/exercises/make-a-landscape-tablet-platformer.html#lang=en)

[068-make-a-landscape-tablet-platformer.png](068-make-a-landscape-tablet-platformer.png)
