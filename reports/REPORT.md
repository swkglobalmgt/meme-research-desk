# Meme Coin Research Desk: paper results
_Generated 2026-12-23T19:35+00:00 UTC · 7.1 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 129 | 36 | 47 | 163 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.2% | 33.3% | 42.6% | 39.3% | – |
| Average win | $19.26 | $17.93 | $18.69 | $14.90 | – |
| Average loss | -$26.56 | -$28.16 | -$25.87 | -$21.65 | – |
| Net P&L after all costs | -$1,227.24 | -$460.75 | -$324.61 | -$1,189.92 | $0.00 |
| Average return per trade | -9.5% | -12.8% | -6.9% | -7.3% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.33 | -2.60 | -2.06 | -4.59 | – |
| Worst drawdown | -$1,227.24 | -$482.52 | -$341.05 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 25 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,227.24 (not positive); t-stat -4.33 below 2.0
- **volume_breakout**: only 36 of 100 completed trades; net P&L after costs is $-460.75 (not positive); t-stat -2.60 below 2.0
- **pullback**: only 47 of 100 completed trades; net P&L after costs is $-324.61 (not positive); t-stat -2.06 below 2.0
- **founder_screen**: net P&L after costs is $-1,189.92 (not positive); t-stat -4.59 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 60,971 · watching now: 215 · snapshots: 15,232
- Safety checks: 5,508 · passed: 306

Most common safety failures:
- too young (< 1h): 4204
- liquidity < $50k (or unknown): 3601
- LP not burned/locked (or unknown): 3334
- top-10 holders >= 30%: 2478
- selling our size loses > 10%: 1463
- no sell route found: 1061
- too few sells in last hour: 387
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6317. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 108 trades so far.

## Signals by strategy
- momentum: {'pending': 1, 'cancelled': 3, 'filled': 129, 'rejected_safety': 3552}
- volume_breakout: {'cancelled': 1, 'filled': 36, 'rejected_safety': 2264}
- pullback: {'filled': 47, 'rejected_safety': 145}
- founder_screen: {'pending': 1, 'cancelled': 4, 'filled': 163, 'rejected_safety': 1101}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
