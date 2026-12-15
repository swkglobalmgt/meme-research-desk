# Meme Coin Research Desk: paper results
_Generated 2026-12-15T10:48+00:00 UTC · 6.0 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 125 | 34 | 45 | 139 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 36.8% | 32.4% | 42.2% | 37.4% | – |
| Average win | $19.51 | $17.58 | $18.81 | $14.52 | – |
| Average loss | -$26.76 | -$28.81 | -$25.83 | -$22.61 | – |
| Net P&L after all costs | -$1,216.30 | -$469.14 | -$314.19 | -$1,211.98 | $0.00 |
| Average return per trade | -9.7% | -13.8% | -7.0% | -8.7% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.33 | -2.71 | -2.04 | -5.10 | – |
| Worst drawdown | -$1,216.30 | -$469.14 | -$314.19 | -$1,211.98 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 21 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,216.30 (not positive); t-stat -4.33 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,211.98 (not positive); t-stat -5.10 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 54,816 · watching now: 202 · snapshots: 13,333
- Safety checks: 4,878 · passed: 276

Most common safety failures:
- too young (< 1h): 3797
- liquidity < $50k (or unknown): 3149
- LP not burned/locked (or unknown): 2951
- top-10 holders >= 30%: 2208
- selling our size loses > 10%: 1298
- no sell route found: 996
- too few sells in last hour: 352
- mint authority NOT revoked: 17
- sell tax 100 bps: 13
- freeze authority NOT revoked: 7
- sell tax 300 bps: 6
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5625. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 94 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 125, 'rejected_safety': 3191}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 2039}
- pullback: {'filled': 45, 'rejected_safety': 128}
- founder_screen: {'pending': 1, 'cancelled': 4, 'filled': 139, 'rejected_safety': 980}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
