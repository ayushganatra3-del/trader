# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T20:10:05.000160+00:00 · 97732 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.09 (-24.91%)

Closed trades 340, win rate 38.5%, fees £8.56, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 14.92 | -0.10 |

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

Today: 42015 decisions in 3600 calls, $0.5209 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T20:10 | 1 / 5 / 24 | cash |  |
| Breezy | 2026-12-14T20:10 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-14T20:10 | 2 / 24 / 4 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.87 | 14.87 | 0 | — | 8.16 | 2.69 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.09 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 4.53 | 0.83 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 10.99 | 3.32 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.14 | 0.14 | 0 | — | -4.03 | -0.88 | -7.85 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.63 | -2.37 | 0 | — | -3.53 | -0.57 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.67 | -4.33 | 80 | 46.2 | 0.57 | 0.27 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.38 | -3.75 | -4.54 | 1 |
| 12 | Hold SPY | benchmark | 93.96 | -6.04 | 0 | — | -9.24 | -2.26 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.10 | -8.90 | 339 | 32.4 | -4.71 | -1.27 | -8.94 | 265 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.82 | -10.18 | 0 | — | -11.96 | -2.41 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.67 | -3.70 | -13.22 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.89 | -14.11 | 599 | 34.9 | -1.62 | -0.36 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.91 | -15.09 | 133 | 21.8 | -8.63 | -6.55 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 80.64 | -19.36 | 156 | 41.0 | -2.56 | -0.61 | -11.99 | 95 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.83 | -4.93 | -16.94 | 66 |
| 24 | Daily: Bullish score | daily | 78.78 | -21.22 | 27 | 22.2 | -18.02 | -4.64 | -18.59 | 18 |
| 25 | Opening range 15m | breakout | 75.25 | -24.75 | 786 | 32.4 | -12.85 | -3.26 | -17.63 | 645 |
| 26 | Agent | meta | 75.09 | -24.91 | 340 | 38.5 | -19.88 | -4.14 | -23.45 | 218 |
| 27 | VWAP reversion · 1h | reversion | 74.77 | -25.23 | 226 | 40.3 | -22.30 | -3.89 | -23.97 | 143 |
| 28 | Connors RSI(2) · 1h | reversion | 72.80 | -27.20 | 292 | 39.4 | -14.84 | -7.11 | -15.77 | 73 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.98 | -28.02 | 3 | 0.0 | -18.29 | -1.99 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.61 | -28.39 | 236 | 33.9 | -19.14 | -8.39 | -19.45 | 54 |
| 31 | Parabolic SAR · 1h | trend | 69.00 | -31.00 | 286 | 29.0 | -30.03 | -6.20 | -31.10 | 196 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.14 | -6.84 | -29.57 | 135 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.52 | -27.01 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 67.61 | -32.39 | 120 | 13.3 | -32.03 | -7.97 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.43 | -34.57 | 341 | 20.5 | -42.36 | -7.06 | -43.54 | 297 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -63.92 | -3.26 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.66 | -35.34 | 39 | 15.4 | -37.39 | -5.07 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.88 | -37.12 | 272 | 21.7 | -38.12 | -6.49 | -38.82 | 205 |
| 39 | Max aggression: 1-day momentum | meta | 62.21 | -37.79 | 42 | 26.2 | -61.14 | -3.88 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.15 | -38.85 | 265 | 24.5 | -36.32 | -8.95 | -37.12 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.84 | -7.66 | -33.05 | 185 |
| 42 | Stochastic reversion · 1h | reversion | 60.28 | -39.72 | 541 | 36.8 | -36.50 | -3.69 | -38.55 | 433 |
| 43 | RSI momentum · 1h | momentum | 59.65 | -40.35 | 250 | 16.8 | -39.70 | -7.97 | -40.00 | 177 |
| 44 | Hold BTC | benchmark | 59.58 | -40.42 | 7 | 14.3 | -44.21 | -5.02 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.68 | -41.32 | 171 | 9.4 | -38.63 | -8.32 | -38.87 | 113 |
| 46 | Donchian 20/10 · 1h | breakout | 58.55 | -41.45 | 236 | 19.5 | -37.81 | -7.31 | -38.47 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 56.70 | -43.30 | 719 | 24.6 | -42.80 | -7.28 | -43.21 | 606 |
| 48 | Triple EMA stack · 1h | trend | 55.44 | -44.56 | 225 | 13.8 | -37.31 | -8.43 | -37.46 | 150 |
| 49 | OBV trend · 1h | momentum | 54.32 | -45.68 | 434 | 18.9 | -45.97 | -9.75 | -46.24 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.69 | -46.31 | 572 | 26.7 | -40.48 | -7.13 | -41.47 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.86 | -47.14 | 380 | 13.4 | -40.53 | -7.80 | -41.17 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.38 | -48.62 | 687 | 33.0 | -38.82 | -5.59 | -41.11 | 190 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.98 | -10.19 | -62.05 | 673 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.29 | -9.60 | -57.51 | 591 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -38.64 | -99.13 | 5388 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.45 | -29.26 | -84.51 | 1395 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.42 | -39.78 | -93.44 | 2300 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.78 | -26.54 | -90.80 | 1842 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.05 | -29.71 | -90.09 | 2156 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.51 | -23.85 | -84.62 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -41.92 | -97.91 | 3314 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.13 | -40.99 | -96.14 | 3199 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.24 | -31.58 | -92.33 | 2103 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.48 | -28.66 | -79.50 | 1493 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.57 | -99.74 | 6239 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.34 | -8.21 | -53.59 | 496 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.88 | -31.81 | -92.88 | 2426 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.25 | -32.03 | -93.26 | 2934 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.94 | -99.79 | 5835 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.58 | -35.75 | -92.58 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.01 | -18.94 | -51.33 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.67 | -23.33 | -82.69 | 1766 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.33 | -11.40 | -59.50 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.79 | -45.72 | -96.79 | 3033 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -37.49 | -4.60 | -42.30 | 238 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.97 | -7.45 | -49.22 | 494 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.82 | -99.18 | 5081 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.04 | -21.34 | -71.04 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.43 | -36.71 | -94.43 | 2621 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.82 | -4.82 | -41.42 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.06 | -4.74 | -45.59 | 255 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.78 | -28.04 | -82.78 | 1542 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.94 | -99.74 | 6369 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.73 | -92.66 | 2511 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.93 | -21.18 | -85.97 | 2011 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.97 | -28.77 | -92.00 | 2132 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -45.80 | -98.36 | 4014 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -40.07 | -90.62 | 2195 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.09 | -27.73 | -67.10 | 762 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.21 | -19.60 | -67.33 | 1074 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.26 | -16.46 | -86.31 | 1873 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.39 | -98.28 | 4404 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.55 | -99.92 | 7888 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.87 | -5.12 | -43.35 | 277 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T20:10 | Agent | sell | SQQQ | 15.18 | 0.12 | selected signal exited |
| 2026-12-14T20:05 | Agent | sell | SOXL | 14.89 | 0.01 | rebalance down |
| 2026-12-14T19:50 | Agent | buy | SOXL | 15.15 | — | rebalance up |
| 2026-12-14T19:45 | MFI reversion · 1h | buy | BITX | 6.44 | — | entry |
| 2026-12-14T19:45 | MFI reversion · 1h | sell | TSLA | 6.50 | 0.05 | target is flat |
| 2026-12-14T19:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T19:30 | MFI reversion · 1h | sell | AMZN | 5.80 | 0.03 | exit signal |
| 2026-12-14T19:15 | MFI reversion · 1h | sell | BITX | 5.69 | -0.02 | target is flat |
| 2026-12-14T19:15 | OBV trend · 1h | sell | META | 13.60 | 0.00 | target is flat |
| 2026-12-14T19:00 | Agent | buy | SQQQ | 15.06 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-14T19:00 | MFI reversion · 1h | buy | DOGE-USD | 5.17 | — | entry signal |
| 2026-12-14T19:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.36 | — | entry signal |
| 2026-12-14T19:00 | VWAP reversion · 1h | buy | XRP-USD | 18.72 | — | entry signal |
| 2026-12-14T18:45 | Agent | sell | SOXL | 15.48 | 0.33 | rebalance down |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | COIN | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Stochastic reversion · 1h | buy | AAPL | 3.55 | — | entry signal |
| 2026-12-14T18:30 | Parabolic SAR · 1h | buy | SQQQ | 17.23 | — | entry signal |
| 2026-12-14T18:00 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | SQQQ | 109.79 | -0.50 | target is flat |
| 2026-12-14T18:00 | Stochastic reversion · 1h | sell | DOGE-USD | 3.16 | -0.08 | stop-loss |
| 2026-12-14T18:00 | Supertrend · 1h | sell | SOL-USD | 15.75 | -0.30 | exit signal |
| 2026-12-14T17:45 | MFI reversion · 1h | buy | BITX | 5.72 | — | entry |
| 2026-12-14T17:45 | OBV trend · 1h | buy | META | 13.59 | — | entry |
| 2026-12-14T17:35 | Agent (aggressive) | buy | SOXL | 40.29 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:35 | Agent | buy | SOXL | 29.89 | — | following Z-score reversion, Candlestick reversal |
| 2026-12-14T17:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | SQQQ | 110.29 | — | entry |
| 2026-12-14T17:30 | Connors RSI(2) · 1h | buy | META | 18.18 | — | entry signal |
| 2026-12-14T17:30 | OBV trend · 1h | sell | META | 14.09 | -0.30 | exit signal |
| 2026-12-14T17:30 | ROC + volume · 1h | sell | NVDA | 13.34 | -0.24 | exit signal |
| 2026-12-14T17:30 | Trend pullback · 1h | buy | SQQQ | 21.26 | — | entry signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | buy | TSLA | 4.59 | — | rebalance up |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | TQQQ | 9.16 | -0.42 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | QQQ | 9.45 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | GOOGL | 9.49 | -0.15 | exit signal |
| 2026-12-14T17:30 | Heikin-Ashi · 1h | sell | ETHU | 9.43 | -0.17 | exit signal |
| 2026-12-14T17:30 | ADX DI cross · 1h | sell | LABU | 16.37 | -0.40 | exit signal |
| 2026-12-14T17:30 | Parabolic SAR · 1h | sell | META | 18.17 | 0.09 | exit signal |
| 2026-12-14T17:30 | Supertrend · 1h | sell | META | 13.33 | 0.29 | exit signal |
| 2026-12-14T17:30 | MACD cross · 1h | sell | UPRO | 3.35 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | TQQQ | 4.93 | -0.21 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | SPY | 5.10 | -0.05 | Kill switch: down 50% from peak |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 20:10:05.000160+00:00 -> 2026-12-14 20:20:05.000160+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
