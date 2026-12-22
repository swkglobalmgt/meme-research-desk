# Meme Coin Research Desk: paper results
_Generated 2026-12-22T19:54+00:00 UTC · 7.0 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 128 | 36 | 46 | 162 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.5% | 33.3% | 41.3% | 38.9% | – |
| Average win | $19.26 | $17.93 | $18.81 | $14.87 | – |
| Average loss | -$26.57 | -$28.16 | -$25.87 | -$21.65 | – |
| Net P&L after all costs | -$1,201.13 | -$460.75 | -$341.05 | -$1,206.35 | $0.00 |
| Average return per trade | -9.4% | -12.8% | -7.4% | -7.4% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.24 | -2.60 | -2.19 | -4.67 | – |
| Worst drawdown | -$1,222.90 | -$482.52 | -$341.05 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 25 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,201.13 (not positive); t-stat -4.24 below 2.0
- **volume_breakout**: only 36 of 100 completed trades; net P&L after costs is $-460.75 (not positive); t-stat -2.60 below 2.0
- **pullback**: only 46 of 100 completed trades; net P&L after costs is $-341.05 (not positive); t-stat -2.19 below 2.0
- **founder_screen**: net P&L after costs is $-1,206.35 (not positive); t-stat -4.67 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 60,280 · watching now: 239 · snapshots: 14,751
- Safety checks: 5,443 · passed: 303

Most common safety failures:
- too young (< 1h): 4170
- liquidity < $50k (or unknown): 3564
- LP not burned/locked (or unknown): 3301
- top-10 holders >= 30%: 2448
- selling our size loses > 10%: 1446
- no sell route found: 1053
- too few sells in last hour: 376
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6242. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 105 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 128, 'rejected_safety': 3514}
- volume_breakout: {'cancelled': 1, 'filled': 36, 'rejected_safety': 2241}
- pullback: {'pending': 1, 'filled': 46, 'rejected_safety': 142}
- founder_screen: {'pending': 1, 'cancelled': 4, 'filled': 162, 'rejected_safety': 1085}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
