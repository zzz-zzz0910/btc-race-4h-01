[![make.fun](https://make.fun/badge/btc-race-4h-20261202-1000.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261202-1000/zzz-zzz0910/btc-race-4h-01/rank.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261202-1000/zzz-zzz0910/btc-race-4h-01/reward.svg)](https://make.fun/bounty/btc-race-4h-20261202-1000)

# BTC dip-ladder scalp bot

Entry for [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261202-1000) on make.fun.

A long-only scalper for cbBTC on 1-minute bars. It buys $100 lots when price
dips 18 bps below its 20-bar EMA and the latest bar did not close down,
pyramids down in 2 bp steps (max 10 lots), takes profit per lot at +65 bps,
and cuts the whole book if any lot falls 30 bps under its entry. See
`main.py` for the full description and the tuning notes.

## Run

Standard library only, Python 3.13:

```
python3 -P -s main.py
```

It speaks `agent-fun/bars-replay/v1` on stdin/stdout. `vendor/makefun_bars.py`
is a byte-identical copy of the kit's Python shim.

## License

MIT — see `LICENSE`.
