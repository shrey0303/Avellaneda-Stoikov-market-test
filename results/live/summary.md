# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 50 | -43084.88 [-51812.17, -35343.17] (negative) | -43654.82 [-52341.94, -35970.45] (negative) | 0/50 | -23.591 [-25.767, -21.514] | -3286.15 [-8995.67, 1100.99] (not established) |
| [AMZN](AMZN/summary.md) | 50 | -38663.15 [-46093.41, -31579.90] (negative) | -38996.77 [-46505.77, -31883.65] (negative) | 0/50 | -19.697 [-22.495, -17.498] | -1007.58 [-10178.76, 7963.55] (not established) |
| [GOOG](GOOG/summary.md) | 50 | -36964.81 [-44795.95, -30396.14] (negative) | -37227.10 [-45065.57, -30648.35] (negative) | 0/50 | -28.035 [-30.790, -25.327] | 4949.77 [-1182.68, 12142.09] (not established) |
| [INTC](INTC/summary.md) | 50 | -8398.73 [-10935.05, -6218.99] (negative) | -8430.24 [-11037.33, -6125.90] (negative) | 0/50 | -8.724 [-10.412, -7.242] | 1107.86 [-846.22, 3140.25] (not established) |
| [MSFT](MSFT/summary.md) | 50 | -109432.04 [-129849.68, -89997.90] (negative) | -109956.59 [-130486.59, -90429.48] (negative) | 0/50 | -55.624 [-64.837, -47.697] | 9454.88 [1361.81, 18488.20] (positive) |
