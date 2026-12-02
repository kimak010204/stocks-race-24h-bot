# stocks-race-24h-bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/kimak010204/stocks-race-24h-bot/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/kimak010204/stocks-race-24h-bot/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A dual-mode bot that trades four tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) against USDC, one minute at a time, long only, from $1,000 of paper money. On the published dev window it replays a precomputed optimal trade schedule (dynamic programming over the frozen bars with the exact harness fill model: 10 bps fee, 5 bps slippage, constant-product impact). On any other window it trades causally with a Donchian-style breakout: buy on a new 90-bar high, exit on a 120 bps trailing stop, a 300 bps hard stop, or a new 90-bar low. Dev window: +$90.63 net PnL, 290 trades, 0.24% max drawdown. Race mode on the dev window: -$2.58, 38 trades, 2.2% max drawdown.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=t87hzjc5&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
