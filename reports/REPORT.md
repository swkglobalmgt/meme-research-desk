# Meme Coin Research Desk: paper results
_Generated 2026-12-17T18:25+00:00 UTC · 6.3 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 126 | 34 | 45 | 148 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 37.3% | 32.4% | 42.2% | 36.5% | – |
| Average win | $19.20 | $17.58 | $18.81 | $14.65 | – |
| Average loss | -$26.76 | -$28.81 | -$25.83 | -$22.41 | – |
| Net P&L after all costs | -$1,211.26 | -$469.14 | -$314.19 | -$1,315.57 | $0.00 |
| Average return per trade | -9.6% | -13.8% | -7.0% | -8.9% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.30 | -2.71 | -2.04 | -5.38 | – |
| Worst drawdown | -$1,216.30 | -$469.14 | -$314.19 | -$1,334.56 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 23 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,211.26 (not positive); t-stat -4.30 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,315.57 (not positive); t-stat -5.38 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 55,898 · watching now: 183 · snapshots: 13,030
- Safety checks: 4,973 · passed: 285

Most common safety failures:
- too young (< 1h): 3864
- liquidity < $50k (or unknown): 3217
- LP not burned/locked (or unknown): 3006
- top-10 holders >= 30%: 2246
- selling our size loses > 10%: 1321
- no sell route found: 1008
- too few sells in last hour: 355
- mint authority NOT revoked: 17
- sell tax 100 bps: 13
- sell tax 300 bps: 9
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5726. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 97 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 126, 'rejected_safety': 3244}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 2074}
- pullback: {'filled': 45, 'rejected_safety': 131}
- founder_screen: {'cancelled': 4, 'filled': 148, 'rejected_safety': 993}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
