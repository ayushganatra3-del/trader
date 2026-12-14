# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T17:11:05.000138+00:00 · 97555 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.73 (-25.27%)

Closed trades 339, win rate 38.3%, fees £8.50, max drawdown -26.28%.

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

Today: 26118 decisions in 3069 calls, $0.3350 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T17:11 | 2 / 2 / 26 | cash |  |
| Breezy | 2026-12-14T17:11 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-14T17:11 | 3 / 22 / 5 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.82 | 14.82 | 0 | — | 7.75 | 2.57 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.29 | 10.29 | 50 | 42.0 | 6.72 | 1.31 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 2.64 | 0.57 | -17.99 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.70 | 0.70 | 0 | — | -2.97 | -0.62 | -7.42 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.21 | -1.79 | 0 | — | -3.28 | -0.51 | -12.28 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.70 | -0.48 | -4.38 | 21 |
| 10 | Copy: Insider buying | copy | 95.96 | -4.04 | 80 | 46.2 | 1.05 | 0.35 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.80 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 94.15 | -5.85 | 0 | — | -9.67 | -2.37 | -11.39 | 1 |
| 13 | Agent (rotation) | meta | 91.24 | -8.76 | 339 | 32.4 | -5.93 | -1.61 | -8.94 | 249 |
| 14 | Copy: Congress Democrats (NANC) | copy | 90.70 | -9.30 | 0 | — | -11.57 | -2.32 | -14.83 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.82 | -3.75 | -14.13 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.65 | -14.35 | 599 | 34.9 | -1.89 | -0.43 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.04 | -14.96 | 133 | 21.8 | -8.49 | -6.56 | -9.64 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.58 | -19.43 | 156 | 41.0 | -4.02 | -1.02 | -11.99 | 92 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.32 | -14.98 | 59 |
| 24 | Daily: Bullish score | daily | 78.96 | -21.04 | 27 | 22.2 | -18.40 | -4.68 | -18.53 | 18 |
| 25 | Opening range 15m | breakout | 75.03 | -24.96 | 786 | 32.4 | -14.68 | -3.75 | -17.63 | 654 |
| 26 | VWAP reversion · 1h | reversion | 74.87 | -25.13 | 226 | 40.3 | -22.06 | -3.84 | -23.97 | 143 |
| 27 | Agent | meta | 74.73 | -25.27 | 339 | 38.3 | -20.29 | -4.24 | -23.45 | 213 |
| 28 | Connors RSI(2) · 1h | reversion | 72.73 | -27.27 | 292 | 39.4 | -15.97 | -6.55 | -16.81 | 77 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.71 | -28.30 | 3 | 0.0 | -20.22 | -2.24 | -28.12 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.51 | -28.49 | 236 | 33.9 | -19.24 | -8.44 | -19.42 | 54 |
| 31 | Parabolic SAR · 1h | trend | 69.29 | -30.71 | 284 | 28.9 | -29.75 | -6.17 | -30.58 | 195 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.09 | -6.66 | -30.04 | 136 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.53 | -6.66 | -27.68 | 99 |
| 34 | Donchian 55/20 · 1h | breakout | 67.57 | -32.43 | 120 | 13.3 | -32.04 | -7.98 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.93 | -34.07 | 339 | 20.6 | -42.37 | -7.22 | -42.72 | 300 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -63.70 | -3.24 | -67.86 | 24 |
| 37 | Daily: Momentum burst | daily | 64.61 | -35.39 | 39 | 15.4 | -37.40 | -5.07 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.92 | -37.08 | 270 | 21.5 | -37.57 | -6.39 | -38.34 | 209 |
| 39 | Max aggression: 1-day momentum | meta | 61.89 | -38.11 | 42 | 26.2 | -61.32 | -3.90 | -61.70 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.07 | -38.93 | 265 | 24.5 | -36.46 | -8.98 | -37.16 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 60.53 | -39.47 | 540 | 36.9 | -36.01 | -3.62 | -38.41 | 429 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.17 | -7.28 | -32.39 | 187 |
| 43 | RSI momentum · 1h | momentum | 59.80 | -40.20 | 250 | 16.8 | -39.58 | -8.10 | -39.89 | 178 |
| 44 | Hold BTC | benchmark | 59.61 | -40.39 | 7 | 14.3 | -44.00 | -4.98 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.96 | -41.04 | 171 | 9.4 | -34.92 | -8.21 | -35.18 | 112 |
| 46 | Donchian 20/10 · 1h | breakout | 58.62 | -41.38 | 236 | 19.5 | -38.33 | -7.45 | -38.64 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 56.92 | -43.08 | 715 | 24.8 | -43.14 | -7.34 | -43.71 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.57 | -44.43 | 225 | 13.8 | -37.80 | -8.47 | -37.88 | 150 |
| 49 | OBV trend · 1h | momentum | 54.57 | -45.43 | 432 | 18.8 | -43.78 | -9.72 | -44.00 | 207 |
| 50 | ROC + volume · 1h | momentum | 53.80 | -46.20 | 568 | 26.9 | -40.20 | -7.09 | -40.91 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.09 | -46.91 | 378 | 13.5 | -41.24 | -8.09 | -41.69 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.72 | -48.28 | 681 | 33.0 | -38.65 | -5.56 | -41.33 | 190 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.27 | -9.32 | -59.48 | 671 |
| 54 | MACD cross · 1h | trend | 50.81 | -49.19 | 618 | 22.3 | -53.53 | -8.32 | -53.53 | 495 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.44 | -9.64 | -57.91 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.05 | -99.15 | 5424 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.54 | -29.19 | -84.55 | 1399 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.44 | -40.81 | -93.45 | 2303 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.90 | -26.32 | -90.91 | 1840 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.13 | -29.81 | -90.14 | 2157 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.64 | -23.97 | -84.66 | 1737 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -41.88 | -97.91 | 3301 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.11 | -41.35 | -96.11 | 3205 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.37 | -31.53 | -92.45 | 2110 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -28.75 | -79.57 | 1493 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.68 | -99.74 | 6255 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.96 | -32.15 | -92.99 | 2430 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.32 | -32.04 | -93.32 | 2939 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.78 | -99.79 | 5839 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -35.89 | -92.58 | 2124 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.15 | -18.97 | -51.40 | 647 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.78 | -23.45 | -82.80 | 1769 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.44 | -11.39 | -59.58 | 1152 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -46.80 | -96.82 | 3033 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.56 | -3.61 | -40.80 | 229 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.75 | -7.15 | -48.29 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.22 | -99.18 | 5081 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.06 | -21.41 | -71.06 | 1200 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.44 | -37.27 | -94.47 | 2623 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.16 | -4.53 | -40.28 | 426 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.58 | -4.32 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.91 | -28.45 | -82.93 | 1549 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.58 | -99.75 | 6374 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.67 | -28.94 | -92.67 | 2509 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.68 | -20.92 | -85.68 | 2045 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.90 | -28.79 | -91.91 | 2125 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -46.13 | -98.35 | 4042 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.61 | -39.75 | -90.64 | 2183 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.11 | -27.83 | -67.11 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.55 | -19.72 | -67.55 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.03 | -16.31 | -86.04 | 1866 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -43.65 | -98.26 | 4415 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.02 | -99.92 | 7904 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.64 | -4.99 | -42.53 | 259 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T17:10 | Agent | sell | SOXL | 14.77 | -0.22 | selected signal exited |
| 2026-12-14T17:10 | MFI reversion · 1h | buy | UPRO | 3.25 | — | rebalance up |
| 2026-12-14T17:10 | MFI reversion · 1h | sell | IWM | 4.72 | -0.03 | stop-loss |
| 2026-12-14T17:10 | ROC + volume · 1h | sell | META | 7.74 | -0.05 | stop-loss |
| 2026-12-14T17:00 | Stochastic reversion · 1h | buy | XRP-USD | 3.79 | — | entry signal |
| 2026-12-14T17:00 | Heikin-Ashi · 1h | sell | SOL-USD | 9.49 | -0.13 | exit signal |
| 2026-12-14T16:55 | Agent | buy | SOXL | 14.99 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T16:50 | Max aggression: 5-day momentum | sell | SOXL | 64.97 | -2.96 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-14T16:50 | Day trade: Stocks in Play ORB | sell | BITX | 22.78 | -0.13 | target is flat |
| 2026-12-14T16:50 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 105.81 | -4.46 | target is flat |
| 2026-12-14T16:50 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 87.15 | -2.32 | target is flat |
| 2026-12-14T16:50 | Stochastic reversion · 1h | sell | XRP-USD | 2.57 | -0.06 | stop-loss |
| 2026-12-14T16:50 | Stochastic reversion · 1h | sell | COIN | 2.76 | -0.09 | stop-loss |
| 2026-12-14T16:50 | Stochastic reversion · 1h | sell | AAPL | 3.20 | -0.05 | stop-loss |
| 2026-12-14T16:50 | VWAP reversion · 1h | sell | XRP-USD | 18.45 | -0.38 | stop-loss |
| 2026-12-14T16:50 | Opening range 30m | buy | SQQQ | 21.40 | — | entry signal |
| 2026-12-14T16:50 | Opening range 15m | buy | SQQQ | 18.75 | — | entry signal |
| 2026-12-14T16:50 | Opening range 15m | sell | AMZN | 18.85 | -0.10 | stop-loss |
| 2026-12-14T16:45 | MFI reversion · 1h | buy | UPRO | 1.46 | — | entry |
| 2026-12-14T16:45 | MFI reversion · 1h | buy | TNA | 4.34 | — | entry |
| 2026-12-14T16:45 | MFI reversion · 1h | sell | BITX | 5.09 | 0.02 | target is flat |
| 2026-12-14T16:45 | Stochastic reversion · 1h | sell | MSFT | 2.85 | -0.04 | stop-loss |
| 2026-12-14T16:45 | Opening range 30m | sell | BITX | 21.40 | -0.34 | exit signal |
| 2026-12-14T16:45 | Opening range 15m | sell | BITX | 18.81 | -0.22 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 17:11:05.000138+00:00 -> 2026-12-14 17:21:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
