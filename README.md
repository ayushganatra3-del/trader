# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T07:25:05.000109+00:00 · 96976 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 6660 decisions in 1332 calls, $0.0930 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T07:25 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-14T07:25 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T07:25 | 0 / 5 / 0 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.00 | 14.00 | 0 | — | 8.45 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.63 | 1.63 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.86 | -3.15 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.05 | -5.95 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.34 | -7.67 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.47 | -7.88 | -8.88 | 51 |
| 14 | Agent (rotation) | meta | 90.35 | -9.65 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.92 | -10.08 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.11 | -13.89 | 131 | 22.1 | -7.72 | -6.40 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.15 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.37 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.85 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.46 | -4.30 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.93 | -27.07 | 291 | 39.5 | -16.75 | -6.70 | -17.82 | 79 |
| 29 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Parabolic SAR · 1h | trend | 71.19 | -28.81 | 280 | 29.3 | -27.25 | -5.69 | -28.33 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.95 | -29.05 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.33 | -30.67 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.19 | -31.81 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.80 | -32.20 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.17 | -32.83 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.81 | -35.19 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.49 | -36.52 | 269 | 21.6 | -38.15 | -6.33 | -39.00 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.36 | -36.64 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.39 | -38.61 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.68 | -39.32 | 249 | 16.5 | -40.58 | -8.16 | -40.83 | 188 |
| 42 | MACD zero-line · 1h | trend | 60.52 | -39.48 | 245 | 21.6 | -32.04 | -7.33 | -32.26 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 60.22 | -39.78 | 531 | 36.7 | -38.54 | -3.97 | -40.01 | 442 |
| 44 | Hold BTC | benchmark | 60.14 | -39.86 | 7 | 14.3 | -43.76 | -4.95 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.92 | -40.08 | 169 | 9.5 | -37.00 | -9.10 | -37.73 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 59.54 | -40.46 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.16 | -42.84 | 711 | 24.8 | -42.92 | -7.23 | -43.51 | 615 |
| 48 | Triple EMA stack · 1h | trend | 56.19 | -43.81 | 223 | 13.9 | -39.86 | -9.08 | -39.88 | 153 |
| 49 | OBV trend · 1h | momentum | 55.63 | -44.37 | 427 | 19.0 | -43.86 | -10.02 | -43.93 | 218 |
| 50 | ROC + volume · 1h | momentum | 55.33 | -44.67 | 567 | 26.8 | -40.75 | -7.20 | -41.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 55.17 | -44.83 | 374 | 13.6 | -39.66 | -7.95 | -39.66 | 290 |
| 52 | MFI reversion · 1h | reversion | 51.78 | -48.22 | 675 | 32.7 | -40.91 | -5.84 | -42.76 | 190 |
| 53 | MACD cross · 1h | trend | 51.31 | -48.69 | 615 | 22.4 | -53.68 | -8.23 | -53.68 | 510 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.40 | -9.79 | -61.75 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.77 | -9.14 | -57.09 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.51 | -99.16 | 5491 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.35 | -30.03 | -84.35 | 1410 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.52 | -41.98 | -93.52 | 2327 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.88 | -26.50 | -90.88 | 1866 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.00 | -30.47 | -90.00 | 2178 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.64 | -24.23 | -84.64 | 1746 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -42.63 | -97.94 | 3364 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.20 | -42.75 | -96.20 | 3238 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.31 | -31.21 | -92.37 | 2156 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -29.87 | -79.55 | 1514 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.06 | -99.73 | 6298 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.99 | -32.23 | -92.99 | 2447 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -32.59 | -93.41 | 2957 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.52 | -99.79 | 5948 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.70 | -36.85 | -92.71 | 2155 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.83 | -18.57 | -51.39 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.89 | -23.68 | -82.89 | 1778 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.52 | -11.37 | -59.52 | 1160 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.89 | -47.81 | -96.89 | 3073 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.82 | -4.34 | -44.42 | 228 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.43 | -7.34 | -50.22 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.44 | -99.18 | 5129 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.07 | -21.75 | -71.08 | 1214 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.50 | -37.54 | -94.50 | 2654 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.53 | -4.29 | -44.59 | 259 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.61 | -4.63 | -42.31 | 433 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.95 | -29.07 | -82.96 | 1561 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.91 | -99.75 | 6461 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.50 | -28.58 | -92.58 | 2535 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.76 | -20.87 | -85.81 | 2051 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.05 | -28.95 | -92.06 | 2145 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -45.63 | -98.35 | 4070 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.79 | -40.63 | -90.80 | 2222 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.08 | -27.94 | -67.10 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.25 | -19.76 | -67.25 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.83 | -16.16 | -86.14 | 1861 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.28 | -98.25 | 4448 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.85 | -99.92 | 8005 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.66 | -5.43 | -45.58 | 292 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T07:00 | OBV trend · 1h | buy | ETH-USD | 11.15 | — | entry signal |
| 2026-12-14T07:00 | OBV trend · 1h | sell | DOGE-USD | 2.91 | -0.01 | rebalance down |
| 2026-12-14T07:00 | MACD cross · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-14T07:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-14T06:30 | Parabolic SAR · 1h | buy | SOL-USD | 3.56 | — | entry |
| 2026-12-14T06:30 | Parabolic SAR · 1h | sell | ETH-USD | 3.56 | -0.02 | rebalance down |
| 2026-12-14T06:00 | OBV trend · 1h | buy | XRP-USD | 13.95 | — | entry signal |
| 2026-12-14T06:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.90 | — | entry signal |
| 2026-12-14T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.15 | — | entry signal |
| 2026-12-14T06:00 | MACD cross · 1h | buy | DOGE-USD | 4.28 | — | entry signal |
| 2026-12-14T06:00 | Triple EMA stack · 1h | buy | DOGE-USD | 14.09 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 7.10 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 11.06 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.79 | -0.01 | rebalance down |
| 2026-12-14T05:00 | MACD cross · 1h | buy | SOL-USD | 4.67 | — | entry signal |
| 2026-12-14T04:00 | OBV trend · 1h | sell | XRP-USD | 13.83 | -0.17 | exit signal |
| 2026-12-14T03:01 | Connors RSI(2) · 1h | sell | BTC-USD | 18.20 | -0.07 | exit signal |
| 2026-12-14T03:01 | OBV trend · 1h | buy | XRP-USD | 14.00 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | XRP-USD | 17.49 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | ETH-USD | 17.89 | — | entry signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.02 | -0.06 | stop-loss |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | ETH-USD | 13.98 | -0.18 | exit signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | DOGE-USD | 12.06 | -0.20 | exit signal |
| 2026-12-14T02:00 | ROC + volume · 1h | sell | XRP-USD | 13.68 | -0.20 | exit signal |
| 2026-12-14T02:00 | Ichimoku · 1h | sell | XRP-USD | 16.70 | -0.30 | exit signal |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | XRP-USD | 17.72 | -0.35 | stop-loss |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | SOL-USD | 17.65 | -0.42 | stop-loss |
| 2026-12-14T02:00 | Supertrend · 1h | buy | XRP-USD | 10.23 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | buy | SOL-USD | 5.34 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | sell | ETH-USD | 8.57 | -0.22 | exit signal |
| 2026-12-14T02:00 | Supertrend · 1h | sell | BTC-USD | 8.88 | -0.19 | exit signal |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 2.31 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 7.46 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 9.77 | -0.21 | stop-loss |
| 2026-12-14T02:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 13.72 | -0.15 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | XRP-USD | 18.22 | -0.05 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.23 | -0.04 | exit signal |
| 2026-12-14T01:00 | Parabolic SAR · 1h | buy | DOGE-USD | 17.24 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | XRP-USD | 18.27 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.27 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 07:25:05.000109+00:00 -> 2026-12-14 07:35:05.000109+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
