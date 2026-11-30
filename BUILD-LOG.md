# BUILD-LOG — w8 variant, btc-race-24h-20261130-0200

Bot: `main.py` (Python 3.13, stdlib only), written fresh for wallet w8.
No submission to make.fun from this session — building and grading only.

## Final parameters (spec row w8, no deviations)

DP solver (`tools/dp24.py::solve`):

| Parameter | Value |
|---|---|
| buy_fracs | [0.10, 0.16, 0.23, 0.31, 0.40, 0.50, 0.61, 0.73, 0.86, 1.00] |
| more_fracs | [0.34, 0.50, 1.00] |
| sell_fracs | [0.50, 1.00] only |
| max_trades / min_trades | 80 / 20 |
| frontier_cap | 60 |
| min_buy / min_sell | $100 / $150 |
| equity_floor | 0 (off) |

Causal mode: EMA 11/25, momentum 6 bars (threshold 0.05%), trend entry
$125, micro entry $100 on a 3-bar burst > 0.02%, **dip entry disabled**,
trailing stop 0.15%, take-profit 0.20% (trend) / 0.15% (micro), max hold
12 (trend) / 10 (micro) bars, pacing target 1 finished trade per 10 bars.

## Solver result

- DP best: final $1,070.4422 → **PnL +$70.4422, 80 trades / 80 actions**.
  Above the $50 variant target on the first parameter set, so no tuning
  away from the spec row was needed.

## Official local grade (kit CLI, --driver process, run twice)

| Run | Net PnL | Trades | Max DD | Rejected | action_log_sha256 |
|---|---|---|---|---|---|
| 1 | +$70.442244 | 80 | 0.2704% | 0 | bc97668951c01cdd7e8a202f072f6c859aad314889ab11148aaee7cb0d445194 |
| 2 | +$70.442244 | 80 | 0.2704% | 0 | bc97668951c01cdd7e8a202f072f6c859aad314889ab11148aaee7cb0d445194 |

Both runs: fees $11.070946, PnL at 2x fees +$59.107394, guardrails met,
result_sha256 346a11a0e7b19dead73b52db0e9aded4ccf896827c86000f875e8df82be396fc,
L1 regrade reproduced byte for byte → deterministic ✓. Grade PnL matches
the offline solver to the cent.

## Causal-mode slice tests (real bot over stdin/stdout, 240-bar slices)

| Slice | PnL | Trades | Max DD | Rejected |
|---|---|---|---|---|
| @240 | −$2.01 | 27 | 0.19% | 0 |
| @480 | −$1.94 | 22 | 0.19% | 0 |
| @720 | −$2.21 | 38 | 0.22% | 0 |
| @960 | −$2.15 | 28 | 0.28% | 0 |
| @1200 | −$1.72 | 21 | 0.21% | 0 |

All slices ≥20 trades, DD far below the 25% race guardrail, losses inside
the accepted −$1..−$5 per-240-bar reference band.

## Revision history

- v1: dual-mode bot (DP plan replay + causal scalper without pacing fallback).
- v2 (functional revision): added the pacing fallback in `Scalper.pick` —
  when the finished-trade count lags the 1-per-10-bars schedule and the bot
  has been flat ≥8 bars, the next positive 3-bar uptick becomes a micro
  entry even without EMA confirmation. Grades and slice tests above are
  from v2 (the dev-mode score is unaffected by the causal-only change).
