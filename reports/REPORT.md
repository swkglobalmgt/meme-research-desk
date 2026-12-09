# Meme Coin Research Desk: paper results
_Generated 2026-12-09T00:05+00:00 UTC · 5.0 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 122 | 34 | 44 | 126 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.7% | 32.4% | 43.2% | 36.5% | – |
| Average win | $19.51 | $17.58 | $18.81 | $15.19 | – |
| Average loss | -$26.83 | -$28.81 | -$25.57 | -$22.08 | – |
| Net P&L after all costs | -$1,141.60 | -$469.14 | -$281.70 | -$1,067.67 | $0.00 |
| Average return per trade | -9.4% | -13.8% | -6.4% | -8.5% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.08 | -2.71 | -1.85 | -4.71 | – |
| Worst drawdown | -$1,141.60 | -$469.14 | -$304.16 | -$1,153.01 | $0.00 |
| Rugs / unsellable hit | 11 | 2 | 0 | 18 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,141.60 (not positive); t-stat -4.08 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 44 of 100 completed trades; net P&L after costs is $-281.70 (not positive); t-stat -1.85 below 2.0
- **founder_screen**: net P&L after costs is $-1,067.67 (not positive); t-stat -4.71 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 52,891 · watching now: 236 · snapshots: 15,036
- Safety checks: 4,690 · passed: 260

Most common safety failures:
- too young (< 1h): 3668
- liquidity < $50k (or unknown): 3036
- LP not burned/locked (or unknown): 2833
- top-10 holders >= 30%: 2137
- selling our size loses > 10%: 1258
- no sell route found: 982
- too few sells in last hour: 349
- mint authority NOT revoked: 17
- sell tax 100 bps: 11
- freeze authority NOT revoked: 7
- sell tax 300 bps: 6
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5413. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 43% of the time. When it was, that trade was charged the real (worse) cost: 89 trades so far.

## Signals by strategy
- momentum: {'cancelled': 2, 'filled': 122, 'rejected_safety': 3072}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 1985}
- pullback: {'filled': 44, 'rejected_safety': 125}
- founder_screen: {'pending': 1, 'cancelled': 3, 'filled': 126, 'rejected_safety': 949}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
