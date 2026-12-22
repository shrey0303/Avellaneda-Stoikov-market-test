# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 55 | -44020.43 [-51680.79, -36740.13] (negative) | -44575.35 [-52242.48, -37268.24] (negative) | 0/55 | -23.531 [-25.657, -21.376] | -2204.24 [-7287.05, 2090.04] (not established) |
| [AMZN](AMZN/summary.md) | 55 | -39494.47 [-46426.77, -32907.24] (negative) | -39876.44 [-46874.13, -33257.41] (negative) | 0/55 | -19.944 [-22.447, -17.846] | -918.42 [-9385.98, 7981.44] (not established) |
| [GOOG](GOOG/summary.md) | 55 | -35298.77 [-42580.03, -28677.31] (negative) | -35562.50 [-42822.63, -28909.86] (negative) | 0/55 | -27.353 [-30.074, -24.867] | 4409.41 [-1019.61, 11491.07] (not established) |
| [INTC](INTC/summary.md) | 55 | -7727.02 [-9975.90, -5672.23] (negative) | -7742.54 [-10087.51, -5576.29] (negative) | 0/55 | -8.258 [-9.799, -6.864] | 1041.16 [-798.57, 2943.43] (not established) |
| [MSFT](MSFT/summary.md) | 55 | -103885.88 [-125493.24, -85827.89] (negative) | -104342.03 [-126051.70, -86250.63] (negative) | 1/55 | -53.221 [-62.450, -45.479] | 9072.25 [1190.34, 16855.37] (positive) |
