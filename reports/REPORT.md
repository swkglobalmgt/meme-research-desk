# Meme Coin Research Desk: paper results
_Generated 2026-12-16T06:33+00:00 UTC · 6.1 weeks of trade data · PAPER ONLY_

| | momentum | volume_breakout | pullback | founder_screen | copy_trader |
|---|---|---|---|---|---|
| Completed trades | 125 | 34 | 45 | 140 | 0 |
| Open positions | 0 | 0 | 0 | 0 | 0 |
| Win rate | 36.8% | 32.4% | 42.2% | 37.1% | – |
| Average win | $19.51 | $17.58 | $18.81 | $14.52 | – |
| Average loss | -$26.76 | -$28.81 | -$25.83 | -$22.77 | – |
| Net P&L after all costs | -$1,216.30 | -$469.14 | -$314.19 | -$1,248.75 | $0.00 |
| Average return per trade | -9.7% | -13.8% | -7.0% | -8.9% | – |
| t-stat (need ≥ 2; shown from 10 trades) | -4.33 | -2.71 | -2.04 | -5.22 | – |
| Worst drawdown | -$1,216.30 | -$469.14 | -$314.19 | -$1,248.75 | $0.00 |
| Rugs / unsellable hit | 12 | 2 | 1 | 22 | 0 |
| Losses worse than -50% | 2 | 2 | 0 | 0 | 0 |
| Decision gate | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL | NOT YET / FAIL |

## Why the gate is not passed yet
- **momentum**: net P&L after costs is $-1,216.30 (not positive); t-stat -4.33 below 2.0
- **volume_breakout**: only 34 of 100 completed trades; net P&L after costs is $-469.14 (not positive); t-stat -2.71 below 2.0
- **pullback**: only 45 of 100 completed trades; net P&L after costs is $-314.19 (not positive); t-stat -2.04 below 2.0
- **founder_screen**: net P&L after costs is $-1,248.75 (not positive); t-stat -5.22 below 2.0
- **copy_trader**: only 0 of 100 completed trades; net P&L after costs is $0.00 (not positive); too few trades for a meaningful t-stat

## Data funnel
- Pools seen: 55,000 · watching now: 178 · snapshots: 13,145
- Safety checks: 4,890 · passed: 277

Most common safety failures:
- too young (< 1h): 3803
- liquidity < $50k (or unknown): 3158
- LP not burned/locked (or unknown): 2954
- top-10 holders >= 30%: 2214
- selling our size loses > 10%: 1302
- no sell route found: 996
- too few sells in last hour: 352
- mint authority NOT revoked: 17
- sell tax 100 bps: 13
- sell tax 300 bps: 7
- freeze authority NOT revoked: 7
- risky token extensions: ['transferHook', 'permanentDelegate']: 5

## Cost check (are our cost assumptions honest?)
- Real Jupiter sell quotes collected: 5641. Median real cost of one sell: 0.2% vs our model 3.0%.
- Quote was worse than our model 42% of the time. When it was, that trade was charged the real (worse) cost: 95 trades so far.

## Signals by strategy
- momentum: {'cancelled': 3, 'filled': 125, 'rejected_safety': 3198}
- volume_breakout: {'cancelled': 1, 'filled': 34, 'rejected_safety': 2042}
- pullback: {'filled': 45, 'rejected_safety': 129}
- founder_screen: {'pending': 1, 'cancelled': 4, 'filled': 140, 'rejected_safety': 984}
- copy_trader: none yet

## Copy-trading fomo traders
- Not screened yet (needs the DUNE_API_KEY secret).

_Note: with several strategies tested at once, one can pass t ≥ 2 by luck. Treat a pass below t ≈ 2.5 with extra suspicion._
