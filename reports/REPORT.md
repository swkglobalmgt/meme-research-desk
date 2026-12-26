# Meme Coin Research Desk: paper results
_Generated 2026-12-26T18:04+00:00 UTC · 7.6 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 132 | 38 | 48 | 168 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.1% | 31.6% | 41.7% | 39.9% | – |
| Average win | $19.33 | $17.93 | $18.69 | $15.01 | – |
| Average loss | -$26.57 | -$27.90 | -$25.86 | -$21.79 | – |
| Net P&L after all costs | -$1,258.28 | -$510.27 | -$350.33 | -$1,195.51 | $0.00 |
| Average return per trade | -9.5% | -13.4% | -7.3% | -7.1% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.39 | -2.87 | -2.21 | -4.51 | – |
| Worst drawdown | -$1,258.28 | -$510.27 | -$350.33 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 26 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,258.28 (not positive); t-stat -4.39 below 2.0
- **volume_breakout**: only 38 of 100 completed trades; net P&L after costs is $-510.27 (not positive); t-stat -2.87 below 2.0
- **pullback**: only 48 of 100 completed trades; net P&L after costs is $-350.33 (not positive); t-stat -2.21 below 2.0
- **founder_screen**: net P&L after costs is $-1,195.51 (not positive); t-stat -4.51 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 63,076 · watching now: 245 · snapshots: 16,498
- Safety checks: 5,720 · passed: 313

Most common safety failures:
- too young (< 1h): 4336
- liquidity < $50k (or unknown): 3727
- LP not burned/locked (or unknown): 3449
- top-10 holders >= 30%: 2571
- selling our size loses > 10%: 1512
- no sell route found: 1086
- too few sells in last hour: 412
- mint authority NOT revoked: 18
- sell tax 100 bps: 15
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 6539. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 112 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 132, 'rejected_safety': 3672}
- volume_breakout: {'cancelled': 1, 'filled': 38, 'rejected_safety': 2326}
- pullback: {'filled': 48, 'rejected_safety': 148}
- founder_screen: {'cancelled': 4, 'filled': 168, 'rejected_safety': 1154}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
