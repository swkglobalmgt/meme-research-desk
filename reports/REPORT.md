# Meme Coin Research Desk: paper results
_Generated 2026-12-27T18:28+00:00 UTC · 7.7 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 133 | 38 | 48 | 169 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.6% | 31.6% | 41.7% | 39.6% | – |
| Average win | $19.18 | $17.93 | $18.69 | $15.01 | – |
| Average loss | -$26.57 | -$27.90 | -$25.86 | -$21.82 | – |
| Net P&L after all costs | -$1,246.17 | -$510.27 | -$350.33 | -$1,220.30 | $0.00 |
| Average return per trade | -9.4% | -13.4% | -7.3% | -7.2% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.34 | -2.87 | -2.21 | -4.60 | – |
| Worst drawdown | -$1,258.28 | -$510.27 | -$350.33 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 26 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,246.17 (not positive); t-stat -4.34 below 2.0
- **volume_breakout**: only 38 of 100 completed trades; net P&L after costs is $-510.27 (not positive); t-stat -2.87 below 2.0
- **pullback**: only 48 of 100 completed trades; net P&L after costs is $-350.33 (not positive); t-stat -2.21 below 2.0
- **founder_screen**: net P&L after costs is $-1,220.30 (not positive); t-stat -4.60 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 63,966 · watching now: 235 · snapshots: 16,658
- Safety checks: 5,800 · passed: 315

Most common safety failures:
- too young (< 1h): 4389
- liquidity < $50k (or unknown): 3779
- LP not burned/locked (or unknown): 3499
- top-10 holders >= 30%: 2601
- selling our size loses > 10%: 1535
- no sell route found: 1088
- too few sells in last hour: 418
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6639. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 113 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 133, 'rejected_safety': 3723}
- volume_breakout: {'cancelled': 1, 'filled': 38, 'rejected_safety': 2350}
- pullback: {'filled': 48, 'rejected_safety': 149}
- founder_screen: {'cancelled': 4, 'filled': 169, 'rejected_safety': 1178}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
