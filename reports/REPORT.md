# Meme Coin Research Desk: paper results
_Generated 2026-12-02T11:47+00:00 UTC · 4.1 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 117 | 33 | 41 | 105 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.6% | 33.3% | 41.5% | 31.4% | – |
| Average win | $19.72 | $17.58 | $18.37 | $14.88 | – |
| Average loss | -$26.76 | -$28.82 | -$25.18 | -$22.83 | – |
| Net P&L after all costs | -$1,085.72 | -$440.54 | -$292.03 | -$1,153.01 | $0.00 |
| Average return per trade | -9.3% | -13.3% | -7.1% | -11.0% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -3.95 | -2.55 | -2.03 | -5.71 | – |
| Worst drawdown | -$1,085.72 | -$440.54 | -$292.03 | -$1,153.01 | $0.00 |
| Rugs / unsellable hit | 10 | 2 | 0 | 13 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,085.72 (not positive); t-stat -3.95 below 2.0
- **volume_breakout**: only 33 of 100 completed trades; net P&L after costs is $-440.54 (not positive); t-stat -2.55 below 2.0
- **pullback**: only 41 of 100 completed trades; net P&L after costs is $-292.03 (not positive); t-stat -2.03 below 2.0
- **founder_screen**: net P&L after costs is $-1,153.01 (not positive); t-stat -5.71 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 49,935 · watching now: 222 · snapshots: 18,639
- Safety checks: 4,455 · passed: 232

Most common safety failures:
- too young (< 1h): 3539
- liquidity < $50k (or unknown): 2914
- LP not burned/locked (or unknown): 2703
- top-10 holders >= 30%: 2064
- selling our size loses > 10%: 1219
- no sell route found: 968
- too few sells in last hour: 344
- mint authority NOT revoked: 17
- sell tax 100 bps: 11
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5
- sell tax 300 bps: 4

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5151. Median real cost of one sell: 0.3% vs our model 3.0%.
- Quote was worse than our model 43% of the time. When it was, that trade was charged the real (worse) cost: 83 trades so far.

## Signals by strategy
- momentum: {'pending': 1, 'cancelled': 1, 'filled': 117, 'rejected_safety': 2928}
- volume_breakout: {'cancelled': 1, 'filled': 33, 'rejected_safety': 1930}
- pullback: {'filled': 41, 'rejected_safety': 118}
- founder_screen: {'pending': 2, 'cancelled': 1, 'filled': 105, 'rejected_safety': 910}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
