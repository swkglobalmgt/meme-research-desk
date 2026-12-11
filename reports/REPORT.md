# Meme Coin Research Desk: paper results
_Generated 2026-12-11T06:35+00:00 UTC · 5.4 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 123 | 34 | 45 | 133 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.4% | 32.4% | 42.2% | 36.8% | – |
| Average win | $19.51 | $17.58 | $18.81 | $15.17 | – |
| Average loss | -$26.91 | -$28.81 | -$25.83 | -$22.53 | – |
| Net P&L after all costs | -$1,174.63 | -$469.14 | -$314.19 | -$1,149.67 | $0.00 |
| Average return per trade | -9.5% | -13.8% | -7.0% | -8.6% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.19 | -2.71 | -2.04 | -4.89 | – |
| Worst drawdown | -$1,174.63 | -$469.14 | -$314.19 | -$1,172.29 | $0.00 |
| Rugs / unsellable hit | 11 | 2 | 1 | 21 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,174.63 (not positive); t-stat -4.19 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,149.67 (not positive); t-stat -4.89 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 53,690 · watching now: 206 · snapshots: 14,419
- Safety checks: 4,750 · passed: 267

Most common safety failures:
- too young (< 1h): 3704
- liquidity < $50k (or unknown): 3065
- LP not burned/locked (or unknown): 2869
- top-10 holders >= 30%: 2159
- selling our size loses > 10%: 1272
- no sell route found: 985
- too few sells in last hour: 351
- mint authority NOT revoked: 17
- sell tax 100 bps: 12
- freeze authority NOT revoked: 7
- sell tax 300 bps: 6
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5484. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 94 trades so far.

## Signals by strategy
- momentum: {'cancelled': 2, 'filled': 123, 'rejected_safety': 3112}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 1999}
- pullback: {'filled': 45, 'rejected_safety': 126}
- founder_screen: {'pending': 1, 'cancelled': 3, 'filled': 133, 'rejected_safety': 959}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
