# Meme Coin Research Desk: paper results
_Generated 2026-12-06T21:16+00:00 UTC · 4.7 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 121 | 33 | 44 | 117 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 38.0% | 33.3% | 43.2% | 36.8% | – |
| Average win | $19.51 | $17.58 | $18.81 | $15.20 | – |
| Average loss | -$26.71 | -$28.82 | -$25.57 | -$22.88 | – |
| Net P&L after all costs | -$1,105.47 | -$440.54 | -$281.70 | -$1,039.95 | $0.00 |
| Average return per trade | -9.1% | -13.3% | -6.4% | -8.9% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -3.97 | -2.55 | -1.85 | -4.72 | – |
| Worst drawdown | -$1,105.47 | -$440.54 | -$304.16 | -$1,153.01 | $0.00 |
| Rugs / unsellable hit | 10 | 2 | 0 | 17 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,105.47 (not positive); t-stat -3.97 below 2.0
- **volume_breakout**: only 33 of 100 completed trades; net P&L after costs is $-440.54 (not positive); t-stat -2.55 below 2.0
- **pullback**: only 44 of 100 completed trades; net P&L after costs is $-281.70 (not positive); t-stat -1.85 below 2.0
- **founder_screen**: net P&L after costs is $-1,039.95 (not positive); t-stat -4.72 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 51,816 · watching now: 201 · snapshots: 15,528
- Safety checks: 4,596 · passed: 250

Most common safety failures:
- too young (< 1h): 3611
- liquidity < $50k (or unknown): 2988
- LP not burned/locked (or unknown): 2777
- top-10 holders >= 30%: 2100
- selling our size loses > 10%: 1238
- no sell route found: 975
- too few sells in last hour: 346
- mint authority NOT revoked: 17
- sell tax 100 bps: 11
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5
- sell tax 300 bps: 4

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5311. Median real cost of one sell: 0.3% vs our model 3.0%.
- Quote was worse than our model 43% of the time. When it was, that trade was charged the real (worse) cost: 86 trades so far.

## Signals by strategy
- momentum: {'cancelled': 2, 'filled': 121, 'rejected_safety': 3008}
- volume_breakout: {'cancelled': 1, 'filled': 33, 'rejected_safety': 1964}
- pullback: {'filled': 44, 'rejected_safety': 124}
- founder_screen: {'pending': 2, 'cancelled': 3, 'filled': 117, 'rejected_safety': 936}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
