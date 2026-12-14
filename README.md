# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T19:10:05.000150+00:00 · 97673 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.31 (-24.69%)

Closed trades 339, win rate 38.3%, fees £8.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 14.97 | +0.22 |
| SQQQ | 15.09 | +0.03 |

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

Today: 36744 decisions in 3423 calls, $0.4592 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T19:10 | 2 / 11 / 17 | cash |  |
| Breezy | 2026-12-14T19:10 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-14T19:10 | 4 / 23 / 3 | COIN 65% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.04 | 15.04 | 0 | — | 7.92 | 2.63 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.24 | 1.23 | -9.11 | 27 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 2.64 | 0.57 | -17.99 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.75 | 3.53 | -4.07 | 206 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.69 | 0.69 | 0 | — | -2.63 | -0.53 | -7.64 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.66 | -2.34 | 0 | — | -3.53 | -0.57 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.80 | -4.20 | 80 | 46.2 | 0.64 | 0.28 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.85 | -3.85 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 94.15 | -5.85 | 0 | — | -9.45 | -2.31 | -11.11 | 1 |
| 13 | Agent (rotation) | meta | 91.13 | -8.87 | 339 | 32.4 | -6.06 | -1.65 | -8.94 | 249 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.86 | -10.14 | 0 | — | -12.05 | -2.43 | -14.34 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -13.97 | -3.80 | -14.13 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.75 | -14.25 | 599 | 34.9 | -1.79 | -0.41 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.77 | -15.23 | 133 | 21.8 | -8.79 | -6.53 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 81.18 | -18.82 | 156 | 41.0 | -3.34 | -0.81 | -11.99 | 93 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.32 | -14.98 | 59 |
| 24 | Daily: Bullish score | daily | 78.84 | -21.16 | 27 | 22.2 | -18.57 | -4.73 | -18.73 | 18 |
| 25 | Agent | meta | 75.31 | -24.69 | 339 | 38.3 | -19.83 | -4.12 | -23.45 | 215 |
| 26 | Opening range 15m | breakout | 75.12 | -24.88 | 786 | 32.4 | -14.60 | -3.73 | -17.63 | 654 |
| 27 | VWAP reversion · 1h | reversion | 74.86 | -25.14 | 226 | 40.3 | -22.10 | -3.85 | -23.97 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 72.86 | -27.14 | 292 | 39.4 | -14.82 | -7.08 | -15.81 | 73 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.82 | -28.18 | 3 | 0.0 | -18.73 | -2.06 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.61 | -28.39 | 236 | 33.9 | -19.15 | -8.40 | -19.45 | 54 |
| 31 | Parabolic SAR · 1h | trend | 68.88 | -31.12 | 286 | 29.0 | -30.15 | -6.20 | -31.10 | 196 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -28.98 | -6.61 | -29.93 | 136 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.53 | -27.03 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 67.55 | -32.45 | 120 | 13.3 | -32.10 | -8.00 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.49 | -34.51 | 341 | 20.5 | -41.98 | -7.17 | -42.55 | 297 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -63.46 | -3.22 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.59 | -35.41 | 39 | 15.4 | -37.46 | -5.08 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.78 | -37.22 | 272 | 21.7 | -37.99 | -6.52 | -38.49 | 208 |
| 39 | Max aggression: 1-day momentum | meta | 62.22 | -37.78 | 42 | 26.2 | -61.15 | -3.88 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.15 | -38.85 | 265 | 24.5 | -36.38 | -8.95 | -37.17 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 60.41 | -39.59 | 541 | 36.8 | -36.24 | -3.65 | -38.41 | 432 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.76 | -7.48 | -32.97 | 184 |
| 43 | RSI momentum · 1h | momentum | 59.70 | -40.30 | 250 | 16.8 | -39.38 | -8.03 | -39.72 | 177 |
| 44 | Hold BTC | benchmark | 59.67 | -40.33 | 7 | 14.3 | -44.06 | -4.99 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 58.78 | -41.22 | 171 | 9.4 | -34.80 | -8.27 | -35.10 | 111 |
| 46 | Donchian 20/10 · 1h | breakout | 58.60 | -41.40 | 236 | 19.5 | -38.50 | -7.48 | -39.04 | 180 |
| 47 | Heikin-Ashi · 1h | trend | 56.71 | -43.29 | 719 | 24.6 | -43.50 | -7.46 | -43.91 | 609 |
| 48 | Triple EMA stack · 1h | trend | 55.48 | -44.52 | 225 | 13.8 | -38.09 | -8.56 | -38.28 | 149 |
| 49 | OBV trend · 1h | momentum | 54.39 | -45.61 | 433 | 18.7 | -43.60 | -9.83 | -43.87 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.71 | -46.29 | 572 | 26.7 | -40.39 | -7.11 | -41.40 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.83 | -47.17 | 380 | 13.4 | -41.42 | -8.06 | -41.98 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.56 | -48.44 | 684 | 32.9 | -38.61 | -5.55 | -41.12 | 190 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.24 | -9.36 | -59.45 | 676 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.00 | -9.52 | -57.28 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -38.90 | -99.14 | 5398 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.46 | -28.90 | -84.49 | 1400 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.36 | -39.57 | -93.36 | 2299 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.89 | -26.40 | -90.90 | 1842 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.08 | -29.77 | -90.11 | 2157 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.56 | -23.86 | -84.64 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.05 | -97.90 | 3310 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.09 | -40.73 | -96.09 | 3197 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.30 | -31.42 | -92.39 | 2100 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.54 | -28.73 | -79.56 | 1494 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.96 | -99.74 | 6273 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.51 | -8.31 | -53.90 | 494 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.83 | -31.91 | -92.86 | 2419 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.26 | -32.02 | -93.27 | 2932 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -55.88 | -99.79 | 5844 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.52 | -36.08 | -92.57 | 2125 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.01 | -18.85 | -51.33 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.31 | -82.68 | 1765 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.79 | -11.51 | -59.88 | 1150 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -45.59 | -96.78 | 3029 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -33.27 | -3.35 | -40.82 | 234 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.98 | -7.21 | -48.35 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.05 | -99.18 | 5087 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.94 | -21.22 | -70.96 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.40 | -36.67 | -94.43 | 2620 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.33 | -4.55 | -40.12 | 429 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.10 | -4.41 | -44.59 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.80 | -28.19 | -82.80 | 1546 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.92 | -99.75 | 6376 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -28.85 | -92.69 | 2516 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.97 | -21.19 | -86.07 | 2046 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -28.78 | -92.05 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.85 | -98.35 | 4022 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -39.94 | -90.61 | 2192 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.15 | -27.87 | -67.15 | 763 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.60 | -19.65 | -67.65 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.23 | -16.46 | -86.32 | 1882 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -43.43 | -98.27 | 4421 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -82.74 | -99.92 | 7891 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.64 | -5.34 | -44.25 | 273 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-14T17:30 | MACD cross · 1h | sell | SOXL | 3.23 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | QQQ | 5.72 | -0.04 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | NVDA | 4.61 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | META | 3.33 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | LABU | 4.23 | -0.10 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | IWM | 1.19 | -0.01 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | GOOGL | 4.26 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | BITX | 3.44 | -0.00 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | AMZN | 3.44 | -0.01 | Kill switch: down 50% from peak |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 19:10:05.000150+00:00 -> 2026-12-14 19:20:05.000150+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
