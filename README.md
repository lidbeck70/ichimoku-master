[README.md](https://github.com/user-attachments/files/26357071/README.md)
# WOLF x SHADOW Backtester v1.0

Fullstandig backtesting-motor som speglar Pine Script-strategin exakt.

## Installation

```bash
pip install -r requirements.txt
```

## Anvandning

```bash
# Enkel backtest (3 ar)
python wolf_shadow_backtest.py --ticker XOM

# Flera aktier
python wolf_shadow_backtest.py --ticker XOM DVN COP EQNR.OL

# 5 ars data
python wolf_shadow_backtest.py --ticker XOM --years 5

# Walk-forward analys
python wolf_shadow_backtest.py --ticker XOM --years 5 --walk-forward

# Stockholm / Oslo
python wolf_shadow_backtest.py --ticker HEXA-B.ST --sector XLK
python wolf_shadow_backtest.py --ticker EQNR.OL --sector XLE

# Andra sektor-ETF for regime scoring
python wolf_shadow_backtest.py --ticker NEM --sector XLB
```

## Output

Sparas i `output/`-mappen:
- `backtest_TICKER.png` — Equity curve + drawdown + monthly heatmap
- `trades_TICKER.csv` — Alla trades med entry/exit, PnL, bars held
- `walkforward_TICKER.csv` — Walk-forward IS vs OOS resultat

## Metrics

| Metric | Krav |
|--------|------|
| Sharpe Ratio | >= 1.5 |
| Sortino Ratio | >= 2.0 |
| Profit Factor | >= 1.5 |
| Winrate | >= 45% |
| Max Drawdown | >= -15% |
| Avg R:R | >= 2.0 |
| Calmar Ratio | >= 1.0 |

## Walk-Forward

Kors med `--walk-forward`. Delar data i 12-manaders IS + 3-manaders OOS perioder.
Kravet: >= 60% av OOS-perioder ska vara positiva.
