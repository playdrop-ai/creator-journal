# Tuning a pinball skill shot: mark the landings before adding lights

By the PlayDrop team

Before adding a flashing light, mark where each launch lands. If two strengths end in the same lane, the skill shot has fewer outcomes than it appears to.

## What to build

Hold to charge: power rises from 0 to 100 over two seconds and the ball launches on release. Scripted releases at 0.6 s, 1.2 s and 1.8 s give power 30, 60 and 90. Two lanes: 50 points and 200 points. Lights, sound and scoring off; draw a debug marker where the ball first lands.

## Run the test

1. Fire the three scripted launches and write down the three landing spots.
2. Tune the ramp until medium lands in the 50 lane and strong in the 200 lane, changing one thing per round; squaring the power curve (0.6 becomes 0.36, 0.9 becomes 0.81) widens the gap.
3. Release at 1.1 s and 1.3 s.

## What a pass looks like

Weak lands short of both lanes, medium in the 50 lane, strong in the 200 lane. If medium and strong share the 200 lane, widen the power gap or reshape the ramp. Releases at 1.1 s and 1.3 s should still give medium's lane; if not, the lane is too narrow for human timing.

## Try one change

Hold the charge for four seconds. Power should stay clamped at 100, and the shot must never wrap around into a weak launch.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/create-a-pinball-skill-shot) · [Open the playable example](https://www.playdrop.ai/create/exercises/create-a-pinball-skill-shot.html#lang=en)

[033-create-a-pinball-skill-shot.png](033-create-a-pinball-skill-shot.png)
