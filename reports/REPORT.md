# Meme Coin Research Desk: paper results
_Generated 2026-12-25T19:18+00:00 UTC · 7.4 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 131 | 37 | 48 | 166 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.4% | 32.4% | 41.7% | 39.2% | – |
| Average win | $19.33 | $17.93 | $18.69 | $14.79 | – |
| Average loss | -$26.54 | -$28.02 | -$25.86 | -$21.79 | – |
| Net P&L after all costs | -$1,229.14 | -$485.39 | -$350.33 | -$1,240.15 | $0.00 |
| Average return per trade | -9.4% | -13.1% | -7.3% | -7.5% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.30 | -2.74 | -2.21 | -4.74 | – |
| Worst drawdown | -$1,229.14 | -$485.39 | -$350.33 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 26 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,229.14 (not positive); t-stat -4.30 below 2.0
- **volume_breakout**: only 37 of 100 completed trades; net P&L after costs is $-485.39 (not positive); t-stat -2.74 below 2.0
- **pullback**: only 48 of 100 completed trades; net P&L after costs is $-350.33 (not positive); t-stat -2.21 below 2.0
- **founder_screen**: net P&L after costs is $-1,240.15 (not positive); t-stat -4.74 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 62,324 · watching now: 180 · snapshots: 16,222
- Safety checks: 5,633 · passed: 311

Most common safety failures:
- too young (< 1h): 4274
- liquidity < $50k (or unknown): 3676
- LP not burned/locked (or unknown): 3394
- top-10 holders >= 30%: 2534
- selling our size loses > 10%: 1486
- no sell route found: 1085
- too few sells in last hour: 403
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6438. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 111 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 131, 'rejected_safety': 3616}
- volume_breakout: {'pending': 1, 'cancelled': 1, 'filled': 37, 'rejected_safety': 2299}
- pullback: {'filled': 48, 'rejected_safety': 147}
- founder_screen: {'pending': 1, 'cancelled': 4, 'filled': 166, 'rejected_safety': 1138}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
