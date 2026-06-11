# -NSQ-Trading-Bots-NinjaTrader-8
Free NinjaTrader 8 strategies that survived walk-forward testing. NSQ Overnight Breakout (NQ, +$22,840, 54.1% win) + NSQ ATR Channel Scalper (ES, +$18,620, 62.3% win). Full NinjaScript source code. nightshiftquant.com/bots/
# NSQ Trading Bots — NinjaTrader 8

Free NinjaScript strategies from [nightshiftquant.com](https://nightshiftquant.com).
Walk-forward tested. Full source code. No black boxes.

---

## Strategies

### NSQ_OvernightBreakout.cs
**NQ Futures · Breakout · 02:30–04:00 ET**

Builds the overnight range (00:00–02:30 ET), then trades the breakout.
One trade per session. Hard exit at 04:00 ET.

| Metric | Result |
|---|---|
| Net P&L | +$22,840 |
| Win Rate | 54.1% |
| Profit Factor | 1.91 |
| Sharpe Ratio | 1.58 |
| Max Drawdown | −$2,480 |
| Total Trades | 312 (2022–2024) |

📄 [View full strategy page](https://nightshiftquant.com/bots/nsq-overnight-breakout/)

---

### NSQ_ATRChannelScalper.cs
**ES Futures · Mean Reversion · 04:00–09:15 ET**

EMA midline + ATR bands. Fades overextended pre-market moves back to the mean.
One long + one short per session. Hard exit at 09:15 ET.

| Metric | Result |
|---|---|
| Net P&L | +$18,620 |
| Win Rate | 62.3% |
| Profit Factor | 1.74 |
| Sharpe Ratio | 1.41 |
| Max Drawdown | −$3,180 |
| Total Trades | 287 (2022–2024) |

📄 [View full strategy page](https://nightshiftquant.com/bots/nsq-atr-channel-scalper/)

---

## Installation

1. Clone or download the `.cs` files
2. Copy to `Documents\NinjaTrader 8\bin\Custom\Strategies\`
3. Compile with F5 in NinjaScript Editor
4. Apply to chart with the ETH session template
5. Run Walk-Forward in Strategy Analyzer before going live

> Start with MNQ / MES (Micro contracts) — $1.25/tick risk vs $12.50 on full contracts.

---

## Philosophy

These strategies follow 3 rules from [nightshiftquant.com/articles/why-ninjatrader-strategies-fail-walk-forward/](https://nightshiftquant.com/articles/why-ninjatrader-strategies-fail-walk-forward/):

- **4 parameters max** — walk-forward compliant, no curve-fitting
- **ATR-based stops** — adapts to volatility, no fixed-dollar stops
- **Hard time exits** — no discretion, no override

---

## Disclaimer

Educational use only. Past performance does not guarantee future results.
Always test with paper trading before risking real capital.
