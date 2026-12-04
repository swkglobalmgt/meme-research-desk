# Meme Coin Research Desk: paper results
_Generated 2026-12-04T21:28+00:00 UTC · 4.4 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 118 | 33 | 42 | 108 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 38.1% | 33.3% | 42.9% | 33.3% | – |
| Average win | $19.43 | $17.58 | $18.61 | $15.11 | – |
| Average loss | -$26.76 | -$28.82 | -$25.18 | -$22.83 | – |
| Net P&L after all costs | -$1,078.99 | -$440.54 | -$269.41 | -$1,100.00 | $0.00 |
| Average return per trade | -9.1% | -13.3% | -6.4% | -10.2% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -3.92 | -2.55 | -1.84 | -5.29 | – |
| Worst drawdown | -$1,085.72 | -$440.54 | -$292.03 | -$1,153.01 | $0.00 |
| Rugs / unsellable hit | 10 | 2 | 0 | 14 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,078.99 (not positive); t-stat -3.92 below 2.0
- **volume_breakout**: only 33 of 100 completed trades; net P&L after costs is $-440.54 (not positive); t-stat -2.55 below 2.0
- **pullback**: only 42 of 100 completed trades; net P&L after costs is $-269.41 (not positive); t-stat -1.84 below 2.0
- **founder_screen**: net P&L after costs is $-1,100.00 (not positive); t-stat -5.29 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 50,487 · watching now: 195 · snapshots: 16,191
- Safety checks: 4,494 · passed: 237

Most common safety failures:
- too young (< 1h): 3558
- liquidity < $50k (or unknown): 2936
- LP not burned/locked (or unknown): 2721
- top-10 holders >= 30%: 2073
- selling our size loses > 10%: 1224
- no sell route found: 972
- too few sells in last hour: 345
- mint authority NOT revoked: 17
- sell tax 100 bps: 11
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5
- sell tax 300 bps: 4

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5196. Median real cost of one sell: 0.3% vs our model 3.0%.
- Quote was worse than our model 43% of the time. When it was, that trade was charged the real (worse) cost: 84 trades so far.

## Signals by strategy
- momentum: {'pending': 1, 'cancelled': 2, 'filled': 118, 'rejected_safety': 2949}
- volume_breakout: {'cancelled': 1, 'filled': 33, 'rejected_safety': 1940}
- pullback: {'filled': 42, 'rejected_safety': 119}
- founder_screen: {'pending': 1, 'cancelled': 3, 'filled': 108, 'rejected_safety': 920}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
