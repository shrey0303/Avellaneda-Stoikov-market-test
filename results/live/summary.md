# Live track record: Avellaneda-Stoikov on real IEX data

Updated after every US trading day by the `live` GitHub Actions workflow. Each stock has its own page with every setting and every day.

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

Inventory strategy at 2 ticks of risk aversion. Mean over days with a 95% bootstrap interval over days.

| stock | days traded | daily P&L, conservative ($) | daily P&L, optimistic ($) | positive days (cons.) | 5 s markout (ticks, cons.) | inventory minus symmetric (cons., $/day) |
|---|---|---|---|---|---|---|
| [AAPL](AAPL/summary.md) | 52 | -42916.06 [-50741.09, -35273.80] (negative) | -43462.35 [-51232.05, -35783.27] (negative) | 0/52 | -23.371 [-25.343, -21.382] | -3026.67 [-8606.77, 1166.95] (not established) |
| [AMZN](AMZN/summary.md) | 52 | -38587.15 [-45727.51, -31971.74] (negative) | -38922.12 [-46112.29, -32325.85] (negative) | 0/52 | -19.679 [-22.358, -17.434] | -176.55 [-9065.07, 8552.28] (not established) |
| [GOOG](GOOG/summary.md) | 52 | -35846.40 [-43609.24, -29121.69] (negative) | -36109.81 [-43853.99, -29312.76] (negative) | 0/52 | -27.796 [-30.513, -25.137] | 4715.10 [-1202.05, 11707.25] (not established) |
| [INTC](INTC/summary.md) | 52 | -8118.11 [-10538.31, -5923.69] (negative) | -8141.54 [-10645.97, -5886.44] (negative) | 0/52 | -8.541 [-10.157, -7.036] | 1125.05 [-777.71, 3093.64] (not established) |
| [MSFT](MSFT/summary.md) | 52 | -106598.01 [-127424.96, -88252.64] (negative) | -107098.25 [-127978.99, -88681.22] (negative) | 1/52 | -54.792 [-63.986, -46.657] | 9569.90 [1754.03, 18004.47] (positive) |
