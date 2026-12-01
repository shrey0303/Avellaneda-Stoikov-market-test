# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 40 | -43442.20 [-53222.25, -34494.45] (negative) | -43961.64 [-53759.34, -35077.55] (negative) | 0/40 | -23.772 [-26.120, -21.542] | -4488.01 [-11382.91, 943.47] (not established) |
| [AMZN](AMZN/summary.md) | 40 | -40679.21 [-50200.53, -32345.96] (negative) | -41018.02 [-50589.01, -32660.20] (negative) | 0/40 | -20.377 [-23.821, -17.775] | 3094.72 [-5858.47, 12077.20] (not established) |
| [GOOG](GOOG/summary.md) | 40 | -37134.40 [-46771.91, -28441.55] (negative) | -37429.82 [-47113.93, -28720.82] (negative) | 0/40 | -28.107 [-31.398, -25.060] | 5215.50 [-1537.19, 13831.41] (not established) |
| [INTC](INTC/summary.md) | 40 | -7965.37 [-10682.90, -5703.63] (negative) | -7959.05 [-10826.41, -5608.95] (negative) | 0/40 | -7.859 [-9.527, -6.412] | 581.98 [-1461.84, 2420.32] (not established) |
| [MSFT](MSFT/summary.md) | 40 | -119899.38 [-144023.75, -97368.61] (negative) | -120518.64 [-144796.13, -98029.29] (negative) | 0/40 | -61.430 [-72.402, -51.605] | 8597.13 [-424.29, 19028.47] (not established) |
