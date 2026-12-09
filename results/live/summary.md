# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 46 | -44447.97 [-53242.81, -36134.67] (negative) | -45006.10 [-53814.28, -36784.22] (negative) | 0/46 | -23.782 [-26.174, -21.555] | -3840.92 [-10131.19, 1088.03] (not established) |
| [AMZN](AMZN/summary.md) | 46 | -39827.75 [-47639.40, -32138.61] (negative) | -40151.98 [-48010.38, -32447.51] (negative) | 0/46 | -19.890 [-22.785, -17.525] | 222.31 [-9160.69, 9742.37] (not established) |
| [GOOG](GOOG/summary.md) | 46 | -37016.32 [-45128.06, -29388.48] (negative) | -37290.97 [-45454.65, -29670.93] (negative) | 0/46 | -28.126 [-31.208, -25.487] | 5136.81 [-795.29, 12905.94] (not established) |
| [INTC](INTC/summary.md) | 46 | -8806.75 [-11548.46, -6498.67] (negative) | -8828.02 [-11732.43, -6421.93] (negative) | 0/46 | -8.698 [-10.405, -7.151] | 1216.82 [-829.58, 3604.86] (not established) |
| [MSFT](MSFT/summary.md) | 46 | -113300.69 [-135746.39, -93995.58] (negative) | -113880.16 [-136486.32, -94479.42] (negative) | 0/46 | -57.766 [-67.237, -49.794] | 8766.48 [560.52, 17349.61] (positive) |
