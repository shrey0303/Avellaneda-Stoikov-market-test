# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 41 | -43559.58 [-53167.40, -34955.35] (negative) | -44089.51 [-53768.38, -35428.00] (negative) | 0/41 | -23.476 [-25.855, -21.188] | -4226.25 [-11413.46, 1090.70] (not established) |
| [AMZN](AMZN/summary.md) | 41 | -40731.34 [-50237.31, -32763.33] (negative) | -41070.34 [-50666.74, -33077.46] (negative) | 0/41 | -20.192 [-23.420, -17.521] | 2958.53 [-5896.62, 12169.60] (not established) |
| [GOOG](GOOG/summary.md) | 41 | -37639.18 [-47238.57, -29254.38] (negative) | -37920.69 [-47564.30, -29544.51] (negative) | 0/41 | -28.172 [-31.350, -25.260] | 4860.46 [-2351.66, 13968.30] (not established) |
| [INTC](INTC/summary.md) | 41 | -7917.31 [-10408.39, -5675.94] (negative) | -7912.74 [-10515.83, -5567.47] (negative) | 0/41 | -7.886 [-9.412, -6.456] | 606.52 [-1198.60, 2470.25] (not established) |
| [MSFT](MSFT/summary.md) | 41 | -119315.86 [-144244.21, -97443.93] (negative) | -119927.78 [-144874.67, -98011.84] (negative) | 0/41 | -60.667 [-72.053, -51.240] | 7742.79 [-1177.04, 18380.22] (not established) |
