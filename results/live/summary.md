# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 54 | -44188.56 [-52190.89, -36943.78] (negative) | -44741.69 [-52753.37, -37452.92] (negative) | 0/54 | -23.233 [-25.194, -21.333] | -2145.35 [-7354.88, 2201.47] (not established) |
| [AMZN](AMZN/summary.md) | 54 | -39145.08 [-46759.35, -32527.00] (negative) | -39513.80 [-47172.22, -32905.29] (negative) | 0/54 | -19.795 [-22.408, -17.625] | -949.44 [-9471.64, 7504.28] (not established) |
| [GOOG](GOOG/summary.md) | 54 | -34820.49 [-42374.09, -28205.77] (negative) | -35079.88 [-42673.17, -28476.92] (negative) | 0/54 | -27.475 [-30.283, -25.007] | 4561.23 [-1273.39, 11331.40] (not established) |
| [INTC](INTC/summary.md) | 54 | -7846.25 [-10266.20, -5768.10] (negative) | -7862.29 [-10361.77, -5714.67] (negative) | 0/54 | -8.333 [-9.949, -6.887] | 1076.24 [-852.94, 2960.16] (not established) |
| [MSFT](MSFT/summary.md) | 54 | -104900.76 [-125013.77, -86431.09] (negative) | -105367.50 [-125440.21, -86783.15] (negative) | 1/54 | -53.797 [-62.499, -45.883] | 9427.51 [1497.82, 17708.63] (positive) |
