# Meme Coin Research Desk: paper results
_Generated 2026-12-13T05:12+00:00 UTC · 5.7 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 124 | 34 | 45 | 136 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.1% | 32.4% | 42.2% | 36.8% | – |
| Average win | $19.51 | $17.58 | $18.81 | $14.95 | – |
| Average loss | -$26.88 | -$28.81 | -$25.83 | -$22.58 | – |
| Net P&L after all costs | -$1,199.34 | -$469.14 | -$314.19 | -$1,194.86 | $0.00 |
| Average return per trade | -9.7% | -13.8% | -7.0% | -8.8% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.27 | -2.71 | -2.04 | -5.05 | – |
| Worst drawdown | -$1,199.34 | -$469.14 | -$314.19 | -$1,194.86 | $0.00 |
| Rugs / unsellable hit | 11 | 2 | 1 | 21 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,199.34 (not positive); t-stat -4.27 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,194.86 (not positive); t-stat -5.05 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 54,249 · watching now: 219 · snapshots: 13,869
- Safety checks: 4,811 · passed: 273

Most common safety failures:
- too young (< 1h): 3744
- liquidity < $50k (or unknown): 3102
- LP not burned/locked (or unknown): 2908
- top-10 holders >= 30%: 2183
- selling our size loses > 10%: 1284
- no sell route found: 988
- too few sells in last hour: 351
- mint authority NOT revoked: 17
- sell tax 100 bps: 13
- freeze authority NOT revoked: 7
- sell tax 300 bps: 6
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5557. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 94 trades so far.

## Signals by strategy
- momentum: {'pending': 2, 'cancelled': 2, 'filled': 124, 'rejected_safety': 3149}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 2022}
- pullback: {'filled': 45, 'rejected_safety': 126}
- founder_screen: {'pending': 2, 'cancelled': 3, 'filled': 136, 'rejected_safety': 968}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
