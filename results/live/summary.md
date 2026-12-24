# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 57 | -44910.22 [-52709.07, -37907.01] (negative) | -45508.44 [-53310.83, -38472.05] (negative) | 0/57 | -23.684 [-25.771, -21.639] | -2129.14 [-7261.40, 1956.36] (not established) |
| [AMZN](AMZN/summary.md) | 57 | -38865.69 [-45879.68, -32672.51] (negative) | -39265.96 [-46281.22, -33050.44] (negative) | 0/57 | -19.743 [-22.183, -17.683] | -1000.09 [-9284.70, 7597.65] (not established) |
| [GOOG](GOOG/summary.md) | 57 | -34063.21 [-41509.88, -27344.88] (negative) | -34339.49 [-41805.65, -27607.09] (negative) | 1/57 | -26.960 [-29.559, -24.309] | 3992.48 [-1529.36, 10403.35] (not established) |
| [INTC](INTC/summary.md) | 57 | -7480.25 [-9700.65, -5502.49] (negative) | -7490.15 [-9809.23, -5433.79] (negative) | 0/57 | -8.097 [-9.599, -6.750] | 1002.97 [-705.56, 2802.57] (not established) |
| [MSFT](MSFT/summary.md) | 57 | -102193.03 [-121720.73, -84804.74] (negative) | -102631.59 [-122142.99, -85201.83] (negative) | 1/57 | -52.419 [-60.832, -44.982] | 8771.94 [1560.25, 16470.51] (positive) |
