# INTC: Avellaneda-Stoikov on real IEX data, day by day

- Traded days: 58 (2026-10-02 to 2026-12-24)
- Calibration-only days: 2; days without IEX data: 2

- IEX only: Alpaca's free plan carries the IEX exchange's own quotes and trades, a few percent of US volume. The strategy is simulated as if it quoted on IEX alone.
- No queue position: IEX data has the best bid and ask, not the order-by-order book. The conservative rule fills a quote only on a trade through its price; the optimistic rule also on a trade at it. The truth lies between the two.
- Calibrated on earlier days only (up to five). The first day of each stock only calibrates.
- P&L is in dollars, one lot of 100 shares per side, 30-minute windows that each start and end flat at the mid, before fees and rebates.

## Headline

Inventory strategy, risk aversion 2 ticks per lot.

- **conservative**: mean daily P&L -7355.72 [-9646.95, -5319.24] dollars (negative); 0 of 58 days positive; 1517 fills a day; 5 s markout -8.017 [-9.574, -6.638] ticks per fill (negative is against us).
- **optimistic**: mean daily P&L -7366.22 [-9730.53, -5255.60] dollars (negative); 0 of 58 days positive; 2541 fills a day; 5 s markout -5.653 [-6.795, -4.604] ticks per fill (negative is against us).

## Every setting

Mean over days, 95% bootstrap interval over days in brackets.

| rule | strategy | risk aversion (ticks) | daily P&L ($) | verdict | positive days | fills/day | 5 s markout (ticks) |
|---|---|---|---|---|---|---|---|
| conservative | inventory | 1 | -7861.03 [-10413.42, -5643.23] | negative | 0/58 | 1630 | -7.799 [-9.350, -6.452] |
| conservative | symmetric | 1 | -8757.85 [-12240.96, -5870.58] | negative | 4/58 | 1527 | -8.218 [-9.838, -6.806] |
| conservative | inventory | 2 | -7355.72 [-9646.95, -5319.24] | negative | 0/58 | 1517 | -8.017 [-9.574, -6.638] |
| conservative | symmetric | 2 | -8338.44 [-11743.70, -5501.27] | negative | 4/58 | 1340 | -8.864 [-10.599, -7.357] |
| conservative | inventory | 4 | -6810.73 [-9007.35, -4878.91] | negative | 0/58 | 1320 | -8.452 [-10.078, -7.033] |
| conservative | symmetric | 4 | -7871.37 [-11205.26, -5127.04] | negative | 6/58 | 1082 | -10.018 [-11.935, -8.371] |
| optimistic | inventory | 1 | -7829.48 [-10463.67, -5537.30] | negative | 0/58 | 2803 | -5.448 [-6.551, -4.438] |
| optimistic | symmetric | 1 | -9030.19 [-12561.65, -5923.36] | negative | 11/58 | 2654 | -5.727 [-6.897, -4.693] |
| optimistic | inventory | 2 | -7366.22 [-9730.53, -5255.60] | negative | 0/58 | 2541 | -5.653 [-6.795, -4.604] |
| optimistic | symmetric | 2 | -8773.93 [-12234.64, -5753.83] | negative | 7/58 | 2258 | -6.306 [-7.562, -5.184] |
| optimistic | inventory | 4 | -6863.67 [-9142.64, -4871.05] | negative | 0/58 | 2148 | -6.070 [-7.316, -4.974] |
| optimistic | symmetric | 4 | -8168.47 [-11680.69, -5282.78] | negative | 7/58 | 1747 | -7.291 [-8.738, -6.023] |

## Does inventory control help?

Daily P&L of the inventory strategy minus the symmetric one, paired by day.

| rule | risk aversion (ticks) | inventory minus symmetric ($/day) | verdict |
|---|---|---|---|
| conservative | 1 | 896.82 [-584.68, 2448.87] | not established |
| conservative | 2 | 982.71 [-683.40, 2829.10] | not established |
| conservative | 4 | 1060.64 [-593.03, 2918.51] | not established |
| optimistic | 1 | 1200.71 [-468.23, 2958.98] | not established |
| optimistic | 2 | 1407.71 [-368.26, 3277.28] | not established |
| optimistic | 4 | 1304.80 [-401.73, 3127.52] | not established |

## Day by day

Inventory strategy at 2 ticks.

![Cumulative P&L](cumulative_pnl.svg)

| date | sigma ($/sqrt s) | A / k (conservative) | P&L conservative ($) | P&L optimistic ($) | fills (cons.) | 5 s markout (ticks, cons.) | IEX data |
|---|---|---|---|---|---|---|---|
| 2026-10-01 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-02 | 0.03676 | 0.2096 / 37.8 | -28953.32 | -29533.70 | 3512 | -14.048 | 100% quoted, 20263 trades |
| 2026-10-05 | 0.03458 | 0.1827 / 31.7 | -17982.03 | -18514.21 | 1813 | -16.001 | 100% quoted, 20854 trades |
| 2026-10-06 | 0.03036 | 0.1596 / 32.3 | -27199.84 | -28277.24 | 3107 | -16.738 | 100% quoted, 22050 trades |
| 2026-10-07 | 0.03001 | 0.1545 / 29.8 | -27924.08 | -29077.36 | 2894 | -16.887 | 100% quoted, 17100 trades |
| 2026-10-08 | 0.02992 | 0.1466 / 28.0 | -23440.90 | -24950.76 | 3028 | -15.149 | 100% quoted, 31296 trades |
| 2026-10-09 | 0.02858 | 0.1431 / 27.1 | -7686.91 | -8454.60 | 955 | -17.342 | 100% quoted, 26508 trades |
| 2026-10-12 | 0.02711 | 0.1370 / 30.3 | -1917.16 | -2162.12 | 416 | -10.779 | 100% quoted, 23043 trades |
| 2026-10-13 | calibration only |  |  |  |  |  | no earlier day to calibrate on; this day only calibrates |
| 2026-10-14 | 0.02428 | 0.1408 / 41.0 | -4865.53 | -4946.51 | 1074 | -8.365 | 100% quoted, 29449 trades |
| 2026-10-15 | 0.02192 | 0.1576 / 52.1 | -11353.03 | -11755.31 | 2895 | -7.699 | 100% quoted, 36726 trades |
| 2026-10-16 | 0.01975 | 0.1645 / 58.1 | -2421.01 | -2074.86 | 1261 | -3.846 | 100% quoted, 29908 trades |
| 2026-10-19 | 0.01801 | 0.1773 / 63.7 | -3319.80 | -3140.96 | 1329 | -5.225 | 100% quoted, 29649 trades |
| 2026-10-20 | 0.01869 | 0.1856 / 64.1 | -1897.85 | -1351.64 | 1595 | -3.741 | 100% quoted, 32079 trades |
| 2026-10-21 | 0.01889 | 0.1903 / 66.1 | -3012.00 | -3003.82 | 1399 | -5.246 | 100% quoted, 31948 trades |
| 2026-10-22 | 0.01853 | 0.1862 / 67.3 | -1056.44 | -808.99 | 1498 | -3.340 | 100% quoted, 43100 trades |
| 2026-10-23 | 0.01691 | 0.1965 / 80.5 | -1805.13 | -1736.00 | 1219 | -3.620 | 100% quoted, 19398 trades |
| 2026-10-26 | 0.01655 | 0.1805 / 79.5 | -4205.08 | -3719.41 | 1527 | -4.902 | 100% quoted, 27865 trades |
| 2026-10-27 | 0.01603 | 0.1811 / 80.2 | -1610.63 | -1421.46 | 1201 | -3.529 | 100% quoted, 29939 trades |
| 2026-10-28 | 0.01554 | 0.1746 / 81.5 | -1609.92 | -1489.04 | 1402 | -3.809 | 100% quoted, 25497 trades |
| 2026-10-29 | 0.01587 | 0.1719 / 83.1 | -2175.55 | -1877.81 | 1219 | -3.584 | 100% quoted, 25844 trades |
| 2026-10-30 | 0.01603 | 0.1566 / 82.0 | -7243.08 | -6716.97 | 4953 | -3.866 | 100% quoted, 124834 trades |
| 2026-11-02 | 0.01702 | 0.2122 / 75.7 | -1921.44 | -1951.75 | 1723 | -3.155 | 100% quoted, 66803 trades |
| 2026-11-03 | 0.01661 | 0.2270 / 77.3 | -1838.92 | -1581.84 | 969 | -4.262 | 100% quoted, 36165 trades |
| 2026-11-04 | 0.01610 | 0.2286 / 78.3 | -5783.48 | -4897.26 | 2543 | -4.088 | 100% quoted, 54552 trades |
| 2026-11-05 | 0.01619 | 0.2514 / 76.2 | -14416.90 | -13728.45 | 4820 | -5.340 | 100% quoted, 64980 trades |
| 2026-11-06 | 0.01775 | 0.2829 / 67.4 | -11962.36 | -11880.82 | 2222 | -7.070 | 100% quoted, 38853 trades |
| 2026-11-09 | 0.01771 | 0.2366 / 64.1 | -19074.41 | -19096.07 | 1426 | -17.939 | 100% quoted, 34942 trades |
| 2026-11-10 | 0.01974 | 0.2204 / 60.4 | -12935.55 | -13002.14 | 1172 | -11.930 | 100% quoted, 18547 trades |
| 2026-11-11 | 0.02133 | 0.2121 / 57.2 | -2454.87 | -2333.88 | 878 | -5.879 | 100% quoted, 31105 trades |
| 2026-11-12 | 0.02052 | 0.1898 / 56.7 | -4658.20 | -4385.59 | 778 | -9.005 | 100% quoted, 20404 trades |
| 2026-11-13 | 0.01928 | 0.1499 / 61.6 | -8514.15 | -8562.43 | 1055 | -12.647 | 100% quoted, 21216 trades |
| 2026-11-16 | 0.01955 | 0.1365 / 66.2 | -6490.01 | -6714.84 | 996 | -9.377 | 100% quoted, 23554 trades |
| 2026-11-17 | 0.01759 | 0.1291 / 68.1 | -3020.47 | -3196.08 | 1252 | -4.986 | 100% quoted, 31244 trades |
| 2026-11-18 | 0.01658 | 0.1449 / 74.3 | -6952.31 | -7020.16 | 1509 | -8.021 | 100% quoted, 25446 trades |
| 2026-11-19 | 0.01748 | 0.1481 / 72.7 | -11244.09 | -11322.24 | 2757 | -6.462 | 100% quoted, 40883 trades |
| 2026-11-20 | 0.01903 | 0.1711 / 69.1 | -4919.38 | -4206.42 | 3496 | -3.692 | 100% quoted, 63095 trades |
| 2026-11-23 | 0.01891 | 0.2224 / 70.2 | -3040.89 | -2860.51 | 1889 | -3.987 | 100% quoted, 37736 trades |
| 2026-11-24 | 0.01949 | 0.2447 / 71.8 | -3841.78 | -3335.34 | 1782 | -4.570 | 100% quoted, 31162 trades |
| 2026-11-25 | 0.01978 | 0.2472 / 70.6 | -2420.99 | -2110.24 | 1575 | -3.656 | 100% quoted, 31092 trades |
| 2026-11-26 | no IEX data |  |  |  |  |  |  |
| 2026-11-27 | 0.01965 | 0.2604 / 73.0 | -1566.00 | -1508.44 | 763 | -4.730 | 100% quoted, 15558 trades |
| 2026-11-30 | 0.01770 | 0.2334 / 75.8 | -9879.24 | -9654.82 | 838 | -15.835 | 100% quoted, 22802 trades |
| 2026-12-01 | 0.01648 | 0.1794 / 76.7 | -5995.20 | -6060.08 | 1148 | -8.994 | 100% quoted, 22614 trades |
| 2026-12-02 | 0.01575 | 0.1598 / 74.3 | -14411.98 | -14344.60 | 1629 | -8.240 | 100% quoted, 20287 trades |
| 2026-12-03 | 0.01523 | 0.1408 / 67.4 | -3421.82 | -3296.56 | 1126 | -6.230 | 100% quoted, 27541 trades |
| 2026-12-04 | 0.01492 | 0.1249 / 63.4 | -37636.45 | -38911.70 | 2373 | -16.653 | 100% quoted, 19425 trades |
| 2026-12-07 | 0.01937 | 0.1281 / 51.9 | -7703.62 | -7698.52 | 747 | -15.867 | 100% quoted, 23005 trades |
| 2026-12-08 | 0.01912 | 0.1324 / 53.2 | -17326.91 | -17415.41 | 753 | -29.792 | 100% quoted, 15340 trades |
| 2026-12-09 | 0.02034 | 0.1227 / 51.6 | -5251.00 | -5977.39 | 798 | -12.297 | 100% quoted, 17116 trades |
| 2026-12-10 | 0.02007 | 0.1196 / 54.1 | -1829.13 | -1719.19 | 550 | -5.734 | 100% quoted, 22773 trades |
| 2026-12-11 | 0.01970 | 0.1149 / 54.7 | -7073.14 | -7145.45 | 700 | -14.401 | 100% quoted, 22117 trades |
| 2026-12-14 | 0.01499 | 0.1131 / 68.6 | -672.39 | -581.05 | 594 | -3.639 | 100% quoted, 26189 trades |
| 2026-12-15 | 0.01452 | 0.1100 / 71.1 | -873.20 | -748.86 | 551 | -4.446 | 100% quoted, 20775 trades |
| 2026-12-16 | 0.01187 | 0.1195 / 80.0 | -1331.89 | -1099.28 | 865 | -3.497 | 100% quoted, 26255 trades |
| 2026-12-17 | 0.01138 | 0.1278 / 88.3 | -885.64 | -565.98 | 869 | -2.781 | 100% quoted, 28927 trades |
| 2026-12-18 | 0.01075 | 0.1252 / 88.2 | -670.38 | -637.52 | 699 | -3.091 | 100% quoted, 18047 trades |
| 2026-12-21 | 0.01039 | 0.1254 / 95.6 | -1288.73 | -1276.25 | 649 | -4.190 | 100% quoted, 15960 trades |
| 2026-12-22 | 0.00998 | 0.1151 / 92.6 | -1007.80 | -807.32 | 650 | -3.942 | 100% quoted, 18498 trades |
| 2026-12-23 | 0.00964 | 0.1086 / 91.0 | -380.44 | -291.45 | 318 | -3.381 | 100% quoted, 13659 trades |
| 2026-12-24 | 0.01129 | 0.0943 / 92.8 | -257.59 | -302.13 | 227 | -3.467 | 100% quoted, 6768 trades |
| 2026-12-25 | no IEX data |  |  |  |  |  |  |
