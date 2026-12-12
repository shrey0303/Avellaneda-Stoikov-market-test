# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 49 | -43302.47 [-51742.99, -36080.98] (negative) | -43867.23 [-52403.63, -36623.30] (negative) | 0/49 | -23.735 [-26.052, -21.600] | -3544.46 [-8852.68, 972.10] (not established) |
| [AMZN](AMZN/summary.md) | 49 | -38542.80 [-45947.45, -31694.13] (negative) | -38867.09 [-46346.83, -31934.26] (negative) | 0/49 | -19.628 [-22.238, -17.338] | -973.92 [-9929.75, 8247.20] (not established) |
| [GOOG](GOOG/summary.md) | 49 | -36849.85 [-44770.86, -29894.97] (negative) | -37112.35 [-45128.22, -30094.38] (negative) | 0/49 | -27.764 [-30.495, -25.144] | 4993.37 [-1276.75, 12739.10] (not established) |
| [INTC](INTC/summary.md) | 49 | -8556.41 [-10866.22, -6405.71] (negative) | -8590.43 [-11041.18, -6335.72] (negative) | 0/49 | -8.828 [-10.423, -7.303] | 1129.90 [-894.86, 3235.85] (not established) |
| [MSFT](MSFT/summary.md) | 49 | -111494.63 [-131893.77, -92689.17] (negative) | -112035.29 [-132406.10, -93119.82] (negative) | 0/49 | -56.136 [-65.831, -47.877] | 10070.71 [1794.13, 19252.46] (positive) |
