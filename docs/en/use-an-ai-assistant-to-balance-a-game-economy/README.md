# Same five purchases, two price lists: reading a balance graph

By the PlayDrop team

Replay one fixed purchase path before and after a price change. A change to an item you buy once can only show up once.

## What to build

Items cost 10, 25 and 40 coins. Start with 30 coins; each round adds 20 coins before you buy. Path: round 1 buy 25, round 2 buy 10, round 3 buy 10, round 4 nothing, round 5 buy 40. No random bonuses.

## Run the test

1. Run the path and record the balance after each round.
2. Raise only the 40-coin price to 50 and replay the same path.
3. Graph both balance lines.

## What a pass looks like

Baseline balances are 25, 35, 45, 65, 45. With the new price they are 25, 35, 45, 65, 35. The lines coincide until round five, then differ by 10. If earlier rounds differ, something else changed or random income is still on. A single-round gap also tells you this path barely exercises the change.

## Try one change

Raise the price to 90 instead. The balance before round five is 85, so the purchase must be refused and the balance must stay at 85, never going negative.

[Related PlayDrop tutorial](https://www.playdrop.ai/create/learn/use-an-ai-assistant-to-balance-a-game-economy) · [Open the playable example](https://www.playdrop.ai/create/exercises/use-an-ai-assistant-to-balance-a-game-economy.html#lang=en)

[069-use-an-ai-assistant-to-balance-a-game-economy.png](069-use-an-ai-assistant-to-balance-a-game-economy.png)
