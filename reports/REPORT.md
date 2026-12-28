# Meme Coin Research Desk: paper results
_Generated 2026-12-28T23:22+00:00 UTC · 7.9 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 134 | 38 | 48 | 169 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 38.1% | 31.6% | 41.7% | 39.6% | – |
| Average win | $19.25 | $17.93 | $18.69 | $15.01 | – |
| Average loss | -$26.57 | -$27.90 | -$25.86 | -$21.82 | – |
| Net P&L after all costs | -$1,223.76 | -$510.27 | -$350.33 | -$1,220.30 | $0.00 |
| Average return per trade | -9.1% | -13.4% | -7.3% | -7.2% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.23 | -2.87 | -2.21 | -4.60 | – |
| Worst drawdown | -$1,258.28 | -$510.27 | -$350.33 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 26 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,223.76 (not positive); t-stat -4.23 below 2.0
- **volume_breakout**: only 38 of 100 completed trades; net P&L after costs is $-510.27 (not positive); t-stat -2.87 below 2.0
- **pullback**: only 48 of 100 completed trades; net P&L after costs is $-350.33 (not positive); t-stat -2.21 below 2.0
- **founder_screen**: net P&L after costs is $-1,220.30 (not positive); t-stat -4.60 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 64,785 · watching now: 247 · snapshots: 17,074
- Safety checks: 5,879 · passed: 318

Most common safety failures:
- too young (< 1h): 4433
- liquidity < $50k (or unknown): 3828
- LP not burned/locked (or unknown): 3542
- top-10 holders >= 30%: 2643
- selling our size loses > 10%: 1563
- no sell route found: 1090
- too few sells in last hour: 421
- mint authority NOT revoked: 19
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6739. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 113 trades so far.

## Signals by strategy
- momentum: {'pending': 1, 'cancelled': 3, 'filled': 134, 'rejected_safety': 3771}
- volume_breakout: {'cancelled': 1, 'filled': 38, 'rejected_safety': 2377}
- pullback: {'filled': 48, 'rejected_safety': 149}
- founder_screen: {'pending': 2, 'cancelled': 4, 'filled': 169, 'rejected_safety': 1201}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
