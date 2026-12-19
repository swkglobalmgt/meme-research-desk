# Meme Coin Research Desk: paper results
_Generated 2026-12-19T17:37+00:00 UTC · 6.6 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 127 | 35 | 45 | 155 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.0% | 31.4% | 42.2% | 37.4% | – |
| Average win | $19.20 | $17.58 | $18.81 | $14.25 | – |
| Average loss | -$26.57 | -$28.16 | -$25.83 | -$22.07 | – |
| Net P&L after all costs | -$1,222.90 | -$482.52 | -$314.19 | -$1,314.44 | $0.00 |
| Average return per trade | -9.6% | -13.8% | -7.0% | -8.5% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.35 | -2.78 | -2.04 | -5.28 | – |
| Worst drawdown | -$1,222.90 | -$482.52 | -$314.19 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 25 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,222.90 (not positive); t-stat -4.35 below 2.0
- **volume_breakout**: only 35 of 100 completed trades; net P&L after costs is $-482.52 (not positive); t-stat -2.78 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,314.44 (not positive); t-stat -5.28 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 57,611 · watching now: 262 · snapshots: 13,676
- Safety checks: 5,162 · passed: 294

Most common safety failures:
- too young (< 1h): 3993
- liquidity < $50k (or unknown): 3361
- LP not burned/locked (or unknown): 3141
- top-10 holders >= 30%: 2313
- selling our size loses > 10%: 1365
- no sell route found: 1033
- too few sells in last hour: 362
- mint authority NOT revoked: 17
- sell tax 100 bps: 14
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5921. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 100 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 127, 'rejected_safety': 3351}
- volume_breakout: {'cancelled': 1, 'filled': 35, 'rejected_safety': 2139}
- pullback: {'filled': 45, 'rejected_safety': 134}
- founder_screen: {'cancelled': 4, 'filled': 155, 'rejected_safety': 1029}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
