# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T16:42:05.000132+00:00 · 97526 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.94 (-25.06%)

Closed trades 338, win rate 38.5%, fees £8.49, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-14 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 23517 decisions in 2982 calls, $0.3045 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T16:42 | 0 / 10 / 20 | cash |  |
| Breezy | 2026-12-14T16:42 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-14T16:42 | 4 / 25 / 1 | COIN 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.88 | 14.88 | 0 | — | 7.70 | 2.55 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.29 | 10.29 | 50 | 42.0 | 6.72 | 1.31 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 107.83 | 7.83 | 34 | 55.9 | 4.60 | 0.84 | -16.68 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.23 | 1.23 | 0 | — | -2.63 | -0.53 | -6.82 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.21 | -1.79 | 0 | — | -3.28 | -0.51 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.92 | -0.63 | -4.59 | 21 |
| 10 | Copy: Insider buying | copy | 95.72 | -4.28 | 80 | 46.2 | 0.93 | 0.33 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.91 | -3.91 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 94.64 | -5.36 | 0 | — | -9.16 | -2.23 | -11.39 | 1 |
| 13 | Agent (rotation) | meta | 91.18 | -8.82 | 339 | 32.4 | -5.97 | -1.63 | -8.94 | 249 |
| 14 | Copy: Congress Democrats (NANC) | copy | 90.70 | -9.30 | 0 | — | -11.57 | -2.32 | -14.83 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.33 | -9.67 | 217 | 31.8 | -10.19 | -7.62 | -10.19 | 47 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.82 | -11.18 | 54 | 24.1 | -13.58 | -1.87 | -25.59 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.13 | -3.86 | -14.13 | 1 |
| 19 | Opening range 30m | breakout | 85.75 | -14.25 | 598 | 34.9 | -1.80 | -0.41 | -10.11 | 493 |
| 20 | Trend pullback · 1h | trend | 85.04 | -14.96 | 133 | 21.8 | -8.49 | -6.56 | -9.64 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.58 | -19.43 | 156 | 41.0 | -4.02 | -1.02 | -11.99 | 92 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.32 | -14.98 | 59 |
| 24 | Daily: Bullish score | daily | 79.15 | -20.85 | 27 | 22.2 | -18.37 | -4.68 | -18.37 | 18 |
| 25 | Opening range 15m | breakout | 75.20 | -24.80 | 784 | 32.5 | -14.51 | -3.72 | -17.37 | 653 |
| 26 | VWAP reversion · 1h | reversion | 75.17 | -24.83 | 225 | 40.4 | -21.75 | -3.78 | -23.97 | 143 |
| 27 | Agent | meta | 74.94 | -25.06 | 338 | 38.5 | -20.06 | -4.18 | -23.45 | 212 |
| 28 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 292 | 39.4 | -16.51 | -6.59 | -17.34 | 78 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.98 | -28.02 | 3 | 0.0 | -19.82 | -2.19 | -28.12 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.51 | -28.49 | 236 | 33.9 | -19.24 | -8.44 | -19.40 | 54 |
| 31 | Parabolic SAR · 1h | trend | 69.69 | -30.32 | 284 | 28.9 | -29.35 | -6.14 | -30.24 | 195 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.77 | -6.87 | -30.49 | 135 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.53 | -6.66 | -27.68 | 99 |
| 34 | Donchian 55/20 · 1h | breakout | 67.37 | -32.63 | 120 | 13.3 | -32.25 | -8.04 | -32.60 | 80 |
| 35 | Max aggression: 5-day momentum | meta | 66.84 | -33.16 | 33 | 36.4 | -62.21 | -3.10 | -67.33 | 24 |
| 36 | ADX DI cross · 1h | trend | 66.55 | -33.45 | 339 | 20.6 | -41.91 | -7.14 | -42.30 | 299 |
| 37 | Daily: Momentum burst | daily | 64.38 | -35.62 | 39 | 15.4 | -37.59 | -5.11 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.81 | -37.19 | 270 | 21.5 | -38.29 | -6.46 | -38.78 | 208 |
| 39 | Max aggression: 1-day momentum | meta | 61.88 | -38.12 | 42 | 26.2 | -61.33 | -3.90 | -61.68 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.06 | -38.94 | 265 | 24.5 | -36.46 | -8.98 | -37.16 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 61.05 | -38.95 | 536 | 37.1 | -35.41 | -3.53 | -38.41 | 428 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.17 | -7.28 | -32.39 | 187 |
| 43 | RSI momentum · 1h | momentum | 59.94 | -40.06 | 250 | 16.8 | -38.97 | -7.96 | -39.20 | 177 |
| 44 | Hold BTC | benchmark | 59.92 | -40.08 | 7 | 14.3 | -43.73 | -4.94 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.21 | -40.79 | 171 | 9.4 | -34.64 | -8.15 | -34.90 | 112 |
| 46 | Donchian 20/10 · 1h | breakout | 58.76 | -41.24 | 236 | 19.5 | -38.19 | -7.42 | -38.54 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 57.38 | -42.62 | 714 | 24.8 | -42.67 | -7.23 | -43.19 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.70 | -44.30 | 225 | 13.8 | -37.64 | -8.43 | -37.74 | 150 |
| 49 | OBV trend · 1h | momentum | 54.70 | -45.30 | 432 | 18.8 | -43.75 | -9.74 | -43.94 | 207 |
| 50 | ROC + volume · 1h | momentum | 54.45 | -45.55 | 567 | 26.8 | -39.54 | -6.98 | -40.33 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.66 | -46.34 | 378 | 13.5 | -40.62 | -8.05 | -41.12 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.20 | -47.80 | 679 | 33.0 | -38.15 | -5.45 | -41.39 | 190 |
| 53 | MACD cross · 1h | trend | 51.44 | -48.55 | 618 | 22.3 | -52.93 | -8.16 | -53.25 | 495 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.72 | -9.19 | -59.34 | 672 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.65 | -9.61 | -58.39 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.34 | -99.16 | 5444 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.37 | -29.51 | -84.37 | 1398 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.41 | -40.81 | -93.41 | 2302 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.93 | -26.23 | -90.93 | 1843 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.10 | -29.83 | -90.10 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.57 | -23.85 | -84.62 | 1736 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -42.49 | -97.94 | 3315 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.09 | -41.54 | -96.09 | 3203 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.41 | -92.35 | 2105 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.60 | -28.92 | -79.61 | 1495 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.18 | -99.73 | 6244 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -93.02 | -32.27 | -93.02 | 2431 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.26 | -31.84 | -93.27 | 2939 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.22 | -99.79 | 5847 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.68 | -36.39 | -92.68 | 2131 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.40 | -19.18 | -51.40 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.86 | -23.58 | -82.86 | 1767 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.23 | -11.30 | -59.62 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -46.49 | -96.81 | 3031 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.53 | -3.98 | -42.29 | 227 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.53 | -7.10 | -48.54 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.16 | -99.17 | 5073 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.07 | -21.42 | -71.07 | 1200 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.47 | -37.33 | -94.47 | 2623 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.52 | -4.43 | -40.20 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.00 | -4.23 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.89 | -28.36 | -82.89 | 1548 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -57.43 | -99.74 | 6374 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.88 | -92.65 | 2510 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.55 | -20.76 | -85.59 | 2038 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.87 | -28.82 | -91.88 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.74 | -98.32 | 4023 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.73 | -40.60 | -90.73 | 2190 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.15 | -27.87 | -67.15 | 763 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.33 | -19.71 | -67.33 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.96 | -16.28 | -85.96 | 1860 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.47 | -98.24 | 4402 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.20 | -99.92 | 7915 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.67 | -5.13 | -44.17 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T16:35 | Day trade: Stocks in Play ORB | sell | TECL | 22.28 | -0.78 | target is flat |
| 2026-12-14T16:35 | Day trade: Stocks in Play ORB | sell | SOXL | 22.08 | -0.85 | target is flat |
| 2026-12-14T16:35 | Day trade: Stocks in Play ORB | sell | ETHU | 22.88 | -0.03 | target is flat |
| 2026-12-14T16:35 | Agent (aggressive) | sell | SQQQ | 40.72 | 0.86 | selected signal exited |
| 2026-12-14T16:35 | Agent | sell | SQQQ | 15.09 | 0.32 | selected signal exited |
| 2026-12-14T16:35 | MFI reversion · 1h | buy | MSTR | 4.01 | — | entry |
| 2026-12-14T16:35 | MFI reversion · 1h | sell | AAPL | 4.72 | -0.03 | stop-loss |
| 2026-12-14T16:35 | Keltner breakout · 1h | sell | META | 17.23 | 0.02 | stop-loss |
| 2026-12-14T16:35 | Bollinger breakout · 1h | sell | META | 15.53 | 0.02 | stop-loss |
| 2026-12-14T16:35 | Opening range 15m | sell | AMD | 18.64 | -0.34 | stop-loss |
| 2026-12-14T16:30 | Agent | sell | SQQQ | 15.28 | 0.19 | rebalance down |
| 2026-12-14T16:30 | Volume breakout · 1h | sell | META | 17.96 | 0.09 | exit signal |
| 2026-12-14T16:30 | OBV trend · 1h | sell | PLTR | 13.53 | -0.24 | exit signal |
| 2026-12-14T16:30 | Trend pullback · 1h | sell | PLTR | 20.98 | -0.38 | exit signal |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | buy | TQQQ | 9.58 | — | entry signal |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | buy | QQQ | 9.60 | — | entry signal |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | buy | ETHU | 9.60 | — | entry signal |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | sell | TSLA | 5.47 | 0.24 | rebalance down |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | sell | SOL-USD | 4.15 | -0.02 | rebalance down |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | sell | META | 14.36 | -0.08 | exit signal |
| 2026-12-14T16:30 | Heikin-Ashi · 1h | sell | GOOGL | 4.80 | -0.02 | rebalance down |
| 2026-12-14T16:30 | MACD cross · 1h | buy | IWM | 1.20 | — | entry signal |
| 2026-12-14T16:30 | EMA 9/21 cross · 1h | buy | AMD | 13.48 | — | entry signal |
| 2026-12-14T16:30 | Opening range 30m | sell | ETHU | 21.30 | -0.25 | exit signal |
| 2026-12-14T16:30 | Opening range 15m | sell | ETHU | 18.70 | -0.22 | exit signal |
| 2026-12-14T16:25 | Agent | sell | SOXL | 14.74 | -0.22 | selected signal exited |
| 2026-12-14T16:20 | Agent | buy | SOXL | 14.96 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T16:10 | Opening range 30m | buy | ETHU | 21.54 | — | entry signal |
| 2026-12-14T16:10 | Opening range 15m | buy | ETHU | 18.92 | — | entry signal |
| 2026-12-14T16:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 110.29 | -0.68 | target is flat |
| 2026-12-14T16:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.79 | — | entry signal |
| 2026-12-14T16:00 | Opening range 30m | sell | AMD | 21.24 | -0.48 | stop-loss |
| 2026-12-14T15:55 | Agent (rotation) | sell | LABU | 7.62 | 0.01 | selected signal exited |
| 2026-12-14T15:55 | Agent (rotation) | sell | ETHU | 7.54 | -0.07 | selected signal exited |
| 2026-12-14T15:55 | Opening range 30m | sell | ETHU | 21.52 | -0.20 | exit signal |
| 2026-12-14T15:55 | Opening range 15m | buy | BITX | 9.45 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | buy | AMZN | 9.32 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | buy | AMD | 9.35 | — | rebalance up |
| 2026-12-14T15:55 | Opening range 15m | sell | TECL | 9.42 | -0.21 | stop-loss |
| 2026-12-14T15:55 | Opening range 15m | sell | SOXL | 9.34 | -0.29 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 16:42:05.000132+00:00 -> 2026-12-14 16:52:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
