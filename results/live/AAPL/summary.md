# AAPL: Avellaneda-Stoikov on real IEX data, day by day

- Traded days: 58 (2026-10-02 to 2026-12-24)
- Calibration-only days: 2; days without IEX data: 2

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

## Headline

Inventory strategy, risk aversion 2 ticks per lot.

- **conservative**: mean daily P&L -44517.35 [-51880.82, -37900.33] dollars (negative); 0 of 58 days positive; 5328 fills a day; 5 s markout -24.296 [-26.824, -22.117] ticks per fill (negative is against us).
- **optimistic**: mean daily P&L -45107.16 [-52506.32, -38456.86] dollars (negative); 0 of 58 days positive; 5966 fills a day; 5 s markout -22.380 [-24.753, -20.317] ticks per fill (negative is against us).

## Every setting

Mean over days, 95% bootstrap interval over days in brackets.

| rule | strategy | risk aversion (ticks) | daily P&L ($) | verdict | positive days | fills/day | 5 s markout (ticks) |
|---|---|---|---|---|---|---|---|
| conservative | inventory | 1 | -45802.89 [-53279.83, -39029.67] | negative | 0/58 | 5326 | -24.265 [-26.795, -22.066] |
| conservative | symmetric | 1 | -42672.21 [-50243.21, -36136.62] | negative | 1/58 | 5010 | -24.407 [-26.960, -22.194] |
| conservative | inventory | 2 | -44517.35 [-51880.82, -37900.33] | negative | 0/58 | 5328 | -24.296 [-26.824, -22.117] |
| conservative | symmetric | 2 | -42366.78 [-49895.03, -35789.36] | negative | 1/58 | 4892 | -24.834 [-27.372, -22.599] |
| conservative | inventory | 4 | -42157.09 [-49170.83, -35930.57] | negative | 0/58 | 5195 | -24.530 [-26.979, -22.375] |
| conservative | symmetric | 4 | -41401.44 [-48649.74, -35047.53] | negative | 1/58 | 4676 | -25.600 [-28.184, -23.318] |
| optimistic | inventory | 1 | -46378.29 [-53882.68, -39562.22] | negative | 0/58 | 5991 | -22.341 [-24.766, -20.253] |
| optimistic | symmetric | 1 | -43435.91 [-51199.08, -36776.94] | negative | 2/58 | 5657 | -22.328 [-24.737, -20.252] |
| optimistic | inventory | 2 | -45107.16 [-52506.32, -38456.86] | negative | 0/58 | 5966 | -22.380 [-24.753, -20.317] |
| optimistic | symmetric | 2 | -43014.34 [-50728.80, -36427.28] | negative | 2/58 | 5501 | -22.769 [-25.187, -20.658] |
| optimistic | inventory | 4 | -42778.80 [-49818.76, -36504.46] | negative | 0/58 | 5793 | -22.691 [-24.979, -20.641] |
| optimistic | symmetric | 4 | -42042.85 [-49620.44, -35543.34] | negative | 1/58 | 5220 | -23.604 [-26.064, -21.456] |

## Does inventory control help?

Daily P&L of the inventory strategy minus the symmetric one, paired by day.

| rule | risk aversion (ticks) | inventory minus symmetric ($/day) | verdict |
|---|---|---|---|
| conservative | 1 | -3130.67 [-8378.34, 827.11] | not established |
| conservative | 2 | -2150.57 [-7202.32, 1855.93] | not established |
| conservative | 4 | -755.66 [-5696.23, 3286.58] | not established |
| optimistic | 1 | -2942.37 [-8558.68, 1295.27] | not established |
| optimistic | 2 | -2092.82 [-7628.53, 2186.22] | not established |
| optimistic | 4 | -735.95 [-5928.02, 3522.11] | not established |

## Day by day

Inventory strategy at 2 ticks.

![Cumulative P&L](cumulative_pnl.svg)

| date | sigma ($/sqrt s) | A / k (conservative) | P&L conservative ($) | P&L optimistic ($) | fills (cons.) | 5 s markout (ticks, cons.) | IEX data |
|---|---|---|---|---|---|---|---|
| 2026-10-01 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-02 | 0.03590 | 0.1627 / 21.8 | -20422.65 | -20056.01 | 2805 | -21.307 | 100% quoted, 18831 trades |
| 2026-10-05 | 0.03352 | 0.1556 / 24.5 | -23657.69 | -23811.35 | 4159 | -17.189 | 100% quoted, 21277 trades |
| 2026-10-06 | 0.03492 | 0.1547 / 23.4 | -16586.88 | -16698.85 | 3883 | -16.620 | 100% quoted, 17706 trades |
| 2026-10-07 | 0.03494 | 0.1521 / 22.9 | -19191.59 | -19890.24 | 4187 | -16.319 | 100% quoted, 22360 trades |
| 2026-10-08 | 0.03494 | 0.1561 / 22.6 | -22937.02 | -23554.55 | 4768 | -18.093 | 100% quoted, 21964 trades |
| 2026-10-09 | 0.03552 | 0.1602 / 22.4 | -30969.88 | -31701.81 | 5736 | -17.518 | 100% quoted, 30585 trades |
| 2026-10-12 | 0.03760 | 0.1646 / 20.4 | -27309.15 | -27596.35 | 3327 | -26.526 | 100% quoted, 16325 trades |
| 2026-10-13 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-14 | 0.04355 | 0.1628 / 18.8 | -19274.68 | -20392.63 | 5006 | -14.498 | 100% quoted, 32766 trades |
| 2026-10-15 | 0.04310 | 0.1754 / 19.3 | -13261.23 | -13383.33 | 2902 | -18.648 | 100% quoted, 21362 trades |
| 2026-10-16 | 0.04253 | 0.1672 / 19.7 | -29159.03 | -29472.61 | 6166 | -15.879 | 100% quoted, 29380 trades |
| 2026-10-19 | 0.04269 | 0.1770 / 19.8 | -32431.15 | -33558.76 | 4833 | -23.095 | 100% quoted, 21058 trades |
| 2026-10-20 | 0.04106 | 0.1818 / 19.7 | -58622.64 | -57997.89 | 4256 | -33.597 | 100% quoted, 19216 trades |
| 2026-10-21 | 0.05390 | 0.1790 / 20.8 | -23484.60 | -23720.65 | 4470 | -16.976 | 100% quoted, 19414 trades |
| 2026-10-22 | 0.05449 | 0.1601 / 19.4 | -22919.69 | -23863.97 | 5135 | -11.504 | 100% quoted, 21118 trades |
| 2026-10-23 | 0.05418 | 0.1687 / 17.7 | -34143.81 | -34924.81 | 4547 | -24.544 | 100% quoted, 19025 trades |
| 2026-10-26 | 0.06266 | 0.1529 / 17.0 | -49956.47 | -51251.85 | 5340 | -30.478 | 100% quoted, 22165 trades |
| 2026-10-27 | 0.06605 | 0.1548 / 16.5 | -37592.69 | -38932.58 | 3871 | -31.369 | 100% quoted, 23909 trades |
| 2026-10-28 | 0.05709 | 0.1607 / 17.1 | -18242.35 | -18991.81 | 2915 | -22.848 | 100% quoted, 19597 trades |
| 2026-10-29 | 0.05757 | 0.1600 / 18.0 | -11580.52 | -11787.24 | 2538 | -16.161 | 100% quoted, 22448 trades |
| 2026-10-30 | 0.05669 | 0.1551 / 20.6 | -64029.90 | -65720.71 | 9404 | -20.676 | 100% quoted, 40818 trades |
| 2026-11-02 | 0.05117 | 0.1819 / 20.2 | -62266.35 | -63460.68 | 9692 | -22.000 | 100% quoted, 39739 trades |
| 2026-11-03 | 0.04913 | 0.2006 / 19.3 | -125111.33 | -125529.76 | 12054 | -20.532 | 100% quoted, 37510 trades |
| 2026-11-04 | 0.05612 | 0.2090 / 15.4 | -118452.16 | -120375.69 | 11492 | -30.935 | 100% quoted, 46835 trades |
| 2026-11-05 | 0.06740 | 0.2421 / 14.1 | -110660.16 | -112827.90 | 14483 | -25.187 | 100% quoted, 64164 trades |
| 2026-11-06 | 0.07151 | 0.2904 / 12.5 | -101595.87 | -101959.44 | 7821 | -36.925 | 100% quoted, 27562 trades |
| 2026-11-09 | 0.07380 | 0.2740 / 11.4 | -81119.60 | -82012.08 | 5400 | -44.521 | 100% quoted, 25966 trades |
| 2026-11-10 | 0.08039 | 0.2600 / 11.1 | -45489.20 | -45651.85 | 2960 | -40.985 | 100% quoted, 25690 trades |
| 2026-11-11 | 0.07687 | 0.2518 / 13.3 | -36133.44 | -36476.83 | 4802 | -24.631 | 100% quoted, 21401 trades |
| 2026-11-12 | 0.06857 | 0.2230 / 13.5 | -25056.93 | -25747.52 | 2996 | -27.622 | 100% quoted, 26600 trades |
| 2026-11-13 | 0.06529 | 0.1821 / 15.8 | -30096.45 | -31228.66 | 4534 | -23.331 | 100% quoted, 24593 trades |
| 2026-11-16 | 0.05844 | 0.1779 / 18.2 | -26663.18 | -26999.65 | 3167 | -26.494 | 100% quoted, 22498 trades |
| 2026-11-17 | 0.04795 | 0.1743 / 20.8 | -21518.39 | -22235.46 | 4418 | -17.933 | 100% quoted, 25918 trades |
| 2026-11-18 | 0.04225 | 0.1783 / 21.8 | -33275.53 | -34376.75 | 4066 | -24.017 | 100% quoted, 18278 trades |
| 2026-11-19 | 0.04231 | 0.1769 / 23.0 | -38271.83 | -37557.32 | 4963 | -21.241 | 100% quoted, 32498 trades |
| 2026-11-20 | 0.04533 | 0.1928 / 23.3 | -41393.55 | -40863.84 | 7258 | -18.203 | 100% quoted, 39850 trades |
| 2026-11-23 | 0.05030 | 0.2129 / 22.8 | -21931.94 | -21760.85 | 4784 | -16.504 | 100% quoted, 28121 trades |
| 2026-11-24 | 0.04895 | 0.2209 / 22.3 | -84137.38 | -83106.03 | 6456 | -35.154 | 100% quoted, 23920 trades |
| 2026-11-25 | 0.06010 | 0.2193 / 20.6 | -94985.38 | -94742.01 | 6924 | -30.650 | 100% quoted, 36052 trades |
| 2026-11-26 | no IEX data |  |  |  |  |  |  |
| 2026-11-27 | 0.06733 | 0.2427 / 20.4 | -34801.25 | -34798.52 | 2752 | -30.791 | 100% quoted, 13002 trades |
| 2026-11-30 | 0.06626 | 0.2085 / 19.4 | -28954.60 | -29446.65 | 4466 | -19.390 | 100% quoted, 23634 trades |
| 2026-12-01 | 0.06452 | 0.1896 / 19.5 | -48254.57 | -49204.23 | 8218 | -11.619 | 100% quoted, 21007 trades |
| 2026-12-02 | 0.06537 | 0.1863 / 16.8 | -39557.38 | -39634.83 | 4975 | -14.108 | 100% quoted, 17793 trades |
| 2026-12-03 | 0.05710 | 0.1753 / 16.3 | -89946.05 | -90757.74 | 9789 | -22.412 | 100% quoted, 21831 trades |
| 2026-12-04 | 0.05232 | 0.1603 / 12.3 | -40391.00 | -41128.72 | 3620 | -29.626 | 100% quoted, 22340 trades |
| 2026-12-07 | 0.05435 | 0.1759 / 12.7 | -59597.81 | -60967.69 | 4055 | -40.019 | 100% quoted, 16648 trades |
| 2026-12-08 | 0.05639 | 0.1682 / 11.8 | -29171.65 | -30121.67 | 3375 | -25.305 | 100% quoted, 19555 trades |
| 2026-12-09 | 0.05601 | 0.1598 / 12.8 | -28640.18 | -30218.22 | 3723 | -26.913 | 100% quoted, 17001 trades |
| 2026-12-10 | 0.05738 | 0.1598 / 13.1 | -26356.85 | -26528.74 | 2855 | -25.725 | 100% quoted, 26650 trades |
| 2026-12-11 | 0.05463 | 0.1638 / 18.4 | -22217.26 | -22467.01 | 4661 | -16.409 | 100% quoted, 22132 trades |
| 2026-12-14 | 0.05215 | 0.1591 / 17.1 | -32423.17 | -33246.59 | 6454 | -16.508 | 100% quoted, 37424 trades |
| 2026-12-15 | 0.04950 | 0.1792 / 17.5 | -39664.24 | -39975.70 | 6027 | -17.524 | 100% quoted, 23856 trades |
| 2026-12-16 | 0.04989 | 0.1879 / 16.6 | -37726.89 | -37325.40 | 6007 | -18.213 | 100% quoted, 32753 trades |
| 2026-12-17 | 0.04664 | 0.2081 / 17.3 | -86183.74 | -86502.32 | 8298 | -18.555 | 100% quoted, 33749 trades |
| 2026-12-18 | 0.04933 | 0.2149 / 14.8 | -68363.10 | -69506.82 | 9487 | -20.774 | 100% quoted, 35891 trades |
| 2026-12-21 | 0.05305 | 0.2418 / 14.3 | -34941.83 | -35593.26 | 2570 | -39.596 | 100% quoted, 23147 trades |
| 2026-12-22 | 0.05321 | 0.2239 / 15.1 | -49203.47 | -49711.10 | 4000 | -18.081 | 100% quoted, 15753 trades |
| 2026-12-23 | 0.05320 | 0.2130 / 15.1 | -89555.13 | -92625.65 | 3998 | -37.712 | 100% quoted, 11227 trades |
| 2026-12-24 | 0.07376 | 0.1864 / 13.8 | -22123.90 | -22234.28 | 1147 | -59.152 | 100% quoted, 8810 trades |
| 2026-12-25 | no IEX data |  |  |  |  |  |  |
