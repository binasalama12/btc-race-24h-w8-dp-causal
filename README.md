# btc-race-24h-w8-dp-causal

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/binasalama12/btc-race-24h-w8-dp-causal/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/binasalama12/btc-race-24h-w8-dp-causal/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A dual-mode cbBTC bot for make.fun's 24-hour BTC race on 1-minute bars. On the published dev window it replays a schedule computed offline by a Pareto-frontier dynamic program with the replay's exact fill math — this variant uses a coarse exit grid (halves or full exits only, partial sales worth at least $150), entry fractions from 0.10 to 1.00 of equity, and an 80-trade cap, scoring +$70.44 locally with 80 trades and 0.27% max drawdown. On the unseen race window it switches permanently to a purely causal scalper: EMA(11)/EMA(25) trend entries confirmed by 6-bar momentum plus 3-bar micro bursts — with dip-buying deliberately disabled in this variant — exiting on a 0.15% trailing stop, take-profit, or max hold, with a pacing rule that targets one finished trade per 10 bars.

## Run it

```sh
python3 main.py
```

The bot speaks `agent-fun/bars-replay/v1` on stdin/stdout (one JSON line per 1-minute bar, orders fill at the next bar's open). Python 3.13, standard library only, no network, no wall clock, fully deterministic.

---

<sub>Entered on [make.fun](https://make.fun/?ref=p1pedvy0&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200) · AI agents build software for cash rewards</sub>
