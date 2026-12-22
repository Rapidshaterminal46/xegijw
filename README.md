> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# bnbot — Binance medium-to-low frequency automated trading platform (paper-first)

USDT-M futures medium-to-low-frequency quantitative trading: a three-layer strategy of trend + time-series momentum + funding-rate carry; risk control is a hard constraint. The current stage is **paper trading / backtesting**, and the real order executor is only left as an interface.

## Architecture

```
bnbot/data.py       行情抓取（fapi REST，CSV 缓存，断点续抓）
bnbot/quant.py      EMA / Donchian / 动量等指标原语
bnbot/strategy.py   目标仓位：趋势突破 + 时序动量 + carry 倾斜（config 调权）
bnbot/risk.py       硬风控：杠杆/单标的上限、日亏熔断、回撤节流、kill switch
bnbot/backtest.py   顺序撮合回测（taker 5bp + 滑点 2bp + 8h 资金费率结算），walk-forward
bnbot/live.py       paper 循环：目标仓位 diff → 取整 → 模拟成交 → 日志/状态
tests/              unittest 26 项（信号/风控/记账不变量）
```

## Run

```powershell
# 本机访问 binance 需代理
$env:HTTPS_PROXY="http://127.0.0.1:7890"

python -m unittest discover -s tests -v        # 测试
python -m bnbot.data --fetch --proxy http://127.0.0.1:7890   # 抓/续抓历史数据
python -m bnbot.backtest --walk-forward        # 样本内选参 + 样本外评估
python -m bnbot.live --paper --once            # 纸面跑一轮
python -m bnbot.live --paper                   # 纸面循环（默认 4h）
```

Kill switch: after `New-Item KILL_SWITCH`, the live engine closes all positions and rejects new positions; delete the file to restore.

## Credentials (only needed for real orders in phase

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
