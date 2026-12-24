# MEMEBOT — paper trading dashboard

_Fake money. No broker, no keys, no real orders._  
Updated `2026-12-24T04:39:24+00:00`

> 🛑 **HALTED** — KILL SWITCH: equity $315.19 below $325.00. Manual reset required.

## Equity

| | |
|---|---|
| Equity | **$315.19** |
| Return | **-36.96%** (start $500.00) |
| Cash | $315.19 |
| Deployed | $0.00 (0.0%) |
| Open positions | 0 / 8 |
| Closed trades | 55 (5W / 50L, WR 9%) |
| Profit factor | 0.33 |
| Fees + slippage paid | $95.95 |
| Ticks run | 16496 |

## Open positions

_flat_

## Last closed trades

| Token | P&L | % | Held | Exit reason |
|---|---|---|---|---|
| GTA6 | $-5.00 | -100% | 12.8h | ratchet +0% (peak +62%) |
| TE | $-1.35 | -27% | 24.0h | time stop 24h, only -25% |
| GTA | $-5.00 | -100% | 19.4h | stop loss -100% |
| BLG Champion | $-3.53 | -71% | 2.6h | stop loss -69% |
| LEOSTAR | $-5.00 | -100% | 5.8h | stop loss -100% |
| ETF | $-2.06 | -41% | 10.2h | stop loss -40% |
| BLG Champion | $-0.20 | -4% | 1.0h | ratchet +0% (peak +44%) |
| GTAPEPE | $-5.00 | -100% | 1.6h | ratchet +85% (peak +164%) |
| KATIA | $-5.00 | -100% | 1.0h | stop loss -79% |
| BAWSAQ | $-5.00 | -100% | 3.9h | stop loss -99% |
| GTA | $-0.33 | -7% | 24.6h | time stop 25h, only -4% |
| 现货不怕 | $-1.95 | -39% | 1.5h | stop loss -37% |
| LEOSTAR | $+1.63 | +33% | 1.8h | ratchet +25% (peak +77%) |
| WISHMAS | $-1.36 | -27% | 24.0h | time stop 24h, only -25% |
| Trader | $-1.97 | -39% | 3.6h | stop loss -38% |

## Learned weights (v227)

_refit on 2818 observations (2681 shadow, 137 real), 832 winners (30% base rate)_

| Feature | Weight |
|---|---|
| txn_depth | +0.133 |
| turnover | +0.123 |
| liq_quality | +0.120 |
| buy_pressure | +0.081 |
| momentum_accel | +0.045 |
| not_vertical | -0.039 |
| buzz | +0.039 |
| age_sweet | +0.035 |
| dip_in_uptrend | +0.028 |
| fdv_sanity | +0.011 |
| socials | +0.008 |
| paid_boost | +0.003 |

## Last run log
```
tick #16496  equity $315.19  cash $315.19  open 0
  scanning chains + news...
  112 raw candidates across 7 chains, 147 headlines/posts
  4 passed gates | rejected: liquidity too thin x70, no h1 volume x29, already discovered x4, too old x3, unknown age x1
  top: KolMas 0.66 | JESUS 0.53 | JUNE 0.52 | thitcho 0.29
  tick bar 0.66 (top 10% of 4, floor 0.45)
  no entries this tick
  shadow: tracking 30, closed 5 this tick (1 would have won)
    MISSED NI         peak +277296%  (scored 0.21)
    MISSED GTAX       peak +11365%  (scored 0.25)
    MISSED Cheese     peak +10756%  (scored 0.75)
  entries blocked: KILL SWITCH: equity $315.19 below $325.00. Manual reset required.
```
