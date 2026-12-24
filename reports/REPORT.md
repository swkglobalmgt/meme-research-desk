# Meme Coin Research Desk: paper results
_Generated 2026-12-24T19:30+00:00 UTC · 7.3 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 130 | 36 | 47 | 164 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.7% | 33.3% | 42.6% | 39.0% | – |
| Average win | $19.33 | $17.93 | $18.69 | $14.90 | – |
| Average loss | -$26.56 | -$28.16 | -$25.87 | -$21.75 | – |
| Net P&L after all costs | -$1,204.49 | -$460.75 | -$324.61 | -$1,222.12 | $0.00 |
| Average return per trade | -9.3% | -12.8% | -6.9% | -7.5% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.22 | -2.60 | -2.06 | -4.69 | – |
| Worst drawdown | -$1,227.24 | -$482.52 | -$341.05 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 25 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,204.49 (not positive); t-stat -4.22 below 2.0
- **volume_breakout**: only 36 of 100 completed trades; net P&L after costs is $-460.75 (not positive); t-stat -2.60 below 2.0
- **pullback**: only 47 of 100 completed trades; net P&L after costs is $-324.61 (not positive); t-stat -2.06 below 2.0
- **founder_screen**: net P&L after costs is $-1,222.12 (not positive); t-stat -4.69 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 61,676 · watching now: 214 · snapshots: 15,745
- Safety checks: 5,572 · passed: 307

Most common safety failures:
- too young (< 1h): 4240
- liquidity < $50k (or unknown): 3644
- LP not burned/locked (or unknown): 3360
- top-10 holders >= 30%: 2512
- selling our size loses > 10%: 1476
- no sell route found: 1079
- too few sells in last hour: 400
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6371. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 109 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'pending': 1, 'filled': 130, 'rejected_safety': 3579}
- volume_breakout: {'pending': 1, 'cancelled': 1, 'filled': 36, 'rejected_safety': 2286}
- pullback: {'filled': 47, 'rejected_safety': 146}
- founder_screen: {'cancelled': 4, 'filled': 164, 'rejected_safety': 1121}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
