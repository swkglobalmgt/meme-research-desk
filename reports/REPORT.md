# Meme Coin Research Desk: paper results
_Generated 2026-12-05T21:17+00:00 UTC · 4.6 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 120 | 33 | 44 | 111 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 38.3% | 33.3% | 43.2% | 34.2% | – |
| Average win | $19.51 | $17.58 | $18.81 | $15.41 | – |
| Average loss | -$26.73 | -$28.82 | -$25.57 | -$22.86 | – |
| Net P&L after all costs | -$1,080.79 | -$440.54 | -$281.70 | -$1,083.19 | $0.00 |
| Average return per trade | -9.0% | -13.3% | -6.4% | -9.8% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -3.89 | -2.55 | -1.85 | -5.08 | – |
| Worst drawdown | -$1,103.87 | -$440.54 | -$304.16 | -$1,153.01 | $0.00 |
| Rugs / unsellable hit | 10 | 2 | 0 | 14 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,080.79 (not positive); t-stat -3.89 below 2.0
- **volume_breakout**: only 33 of 100 completed trades; net P&L after costs is $-440.54 (not positive); t-stat -2.55 below 2.0
- **pullback**: only 44 of 100 completed trades; net P&L after costs is $-281.70 (not positive); t-stat -1.85 below 2.0
- **founder_screen**: net P&L after costs is $-1,083.19 (not positive); t-stat -5.08 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 51,017 · watching now: 172 · snapshots: 15,800
- Safety checks: 4,535 · passed: 244

Most common safety failures:
- too young (< 1h): 3575
- liquidity < $50k (or unknown): 2956
- LP not burned/locked (or unknown): 2744
- top-10 holders >= 30%: 2081
- selling our size loses > 10%: 1228
- no sell route found: 973
- too few sells in last hour: 345
- mint authority NOT revoked: 17
- sell tax 100 bps: 11
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5
- sell tax 300 bps: 4

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5245. Median real cost of one sell: 0.3% vs our model 3.0%.
- Quote was worse than our model 43% of the time. When it was, that trade was charged the real (worse) cost: 86 trades so far.

## Signals by strategy
- momentum: {'cancelled': 2, 'filled': 120, 'rejected_safety': 2970}
- volume_breakout: {'cancelled': 1, 'filled': 33, 'rejected_safety': 1950}
- pullback: {'filled': 44, 'rejected_safety': 123}
- founder_screen: {'pending': 3, 'cancelled': 3, 'filled': 111, 'rejected_safety': 927}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
