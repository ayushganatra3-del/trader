# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T19:40:05.000126+00:00 · 97703 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.30 (-24.70%)

Closed trades 339, win rate 38.3%, fees £8.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SOXL | 14.95 | +0.20 |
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

Today: 39411 decisions in 3513 calls, $0.4904 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T19:40 | 6 / 18 / 5 | cash |  |
| Breezy | 2026-12-14T19:40 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-14T19:40 | 9 / 20 / 0 | COIN 73% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.90 | 14.90 | 0 | — | 8.25 | 2.71 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.09 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 2.64 | 0.57 | -17.99 | 27 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 10.99 | 3.32 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.41 | 0.41 | 0 | — | -2.52 | -0.50 | -7.77 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.63 | -2.37 | 0 | — | -3.53 | -0.57 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.88 | -4.12 | 80 | 46.2 | 0.75 | 0.30 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.90 | -3.89 | -4.87 | 1 |
| 12 | Hold SPY | benchmark | 94.12 | -5.88 | 0 | — | -9.17 | -2.24 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.17 | -8.83 | 339 | 32.4 | -5.80 | -1.58 | -8.94 | 266 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.95 | -10.05 | 0 | — | -11.84 | -2.38 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.08 | -3.84 | -14.13 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 85.76 | -14.24 | 599 | 34.9 | -1.77 | -0.40 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 84.78 | -15.22 | 133 | 21.8 | -8.77 | -6.53 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Agent (aggressive) | meta | 81.13 | -18.87 | 156 | 41.0 | -1.97 | -0.44 | -11.99 | 95 |
| 23 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.75 | -5.23 | -14.75 | 60 |
| 24 | Daily: Bullish score | daily | 78.84 | -21.16 | 27 | 22.2 | -18.64 | -4.75 | -18.75 | 18 |
| 25 | Agent | meta | 75.30 | -24.70 | 339 | 38.3 | -19.75 | -4.10 | -23.45 | 218 |
| 26 | Opening range 15m | breakout | 75.13 | -24.87 | 786 | 32.4 | -13.70 | -3.50 | -17.63 | 647 |
| 27 | VWAP reversion · 1h | reversion | 74.86 | -25.14 | 226 | 40.3 | -22.08 | -3.84 | -23.97 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 72.85 | -27.14 | 292 | 39.4 | -14.81 | -7.08 | -15.81 | 73 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 71.73 | -28.27 | 3 | 0.0 | -18.67 | -2.05 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 71.63 | -28.37 | 236 | 33.9 | -19.11 | -8.38 | -19.45 | 54 |
| 31 | Parabolic SAR · 1h | trend | 68.89 | -31.11 | 286 | 29.0 | -30.14 | -6.20 | -31.10 | 196 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.29 | -6.73 | -30.04 | 136 |
| 33 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.53 | -27.03 | 98 |
| 34 | Donchian 55/20 · 1h | breakout | 67.55 | -32.45 | 120 | 13.3 | -32.08 | -7.99 | -32.60 | 80 |
| 35 | ADX DI cross · 1h | trend | 65.51 | -34.49 | 341 | 20.5 | -41.95 | -7.17 | -42.55 | 297 |
| 36 | Max aggression: 5-day momentum ⏸ | meta | 64.97 | -35.03 | 34 | 35.3 | -63.48 | -3.22 | -68.69 | 24 |
| 37 | Daily: Momentum burst | daily | 64.60 | -35.40 | 39 | 15.4 | -37.44 | -5.08 | -37.87 | 32 |
| 38 | Supertrend · 1h | trend | 62.80 | -37.20 | 272 | 21.7 | -38.27 | -6.52 | -38.77 | 206 |
| 39 | Max aggression: 1-day momentum | meta | 62.30 | -37.70 | 42 | 26.2 | -61.08 | -3.87 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.17 | -38.83 | 265 | 24.5 | -36.35 | -8.95 | -37.17 | 195 |
| 41 | Stochastic reversion · 1h | reversion | 60.43 | -39.57 | 541 | 36.8 | -36.18 | -3.64 | -38.41 | 433 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.75 | -7.48 | -32.96 | 184 |
| 43 | Hold BTC | benchmark | 59.74 | -40.26 | 7 | 14.3 | -44.05 | -4.99 | -51.56 | 1 |
| 44 | RSI momentum · 1h | momentum | 59.70 | -40.30 | 250 | 16.8 | -39.58 | -7.92 | -39.92 | 177 |
| 45 | EMA 20/50 cross · 1h | trend | 58.79 | -41.21 | 171 | 9.4 | -35.04 | -8.25 | -35.36 | 112 |
| 46 | Donchian 20/10 · 1h | breakout | 58.62 | -41.38 | 236 | 19.5 | -37.99 | -7.35 | -38.72 | 179 |
| 47 | Heikin-Ashi · 1h | trend | 56.73 | -43.27 | 719 | 24.6 | -43.53 | -7.46 | -43.96 | 609 |
| 48 | Triple EMA stack · 1h | trend | 55.48 | -44.52 | 225 | 13.8 | -38.15 | -8.51 | -38.34 | 149 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 434 | 18.9 | -42.75 | -9.55 | -42.93 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.74 | -46.26 | 572 | 26.7 | -40.35 | -7.11 | -41.40 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 52.85 | -47.15 | 380 | 13.4 | -40.39 | -7.74 | -41.00 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.53 | -48.47 | 686 | 32.9 | -38.64 | -5.56 | -41.15 | 190 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.45 | -9.32 | -59.66 | 678 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.06 | -9.47 | -57.37 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -38.67 | -99.13 | 5389 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.42 | -29.08 | -84.45 | 1398 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.35 | -39.60 | -93.36 | 2299 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.83 | -26.47 | -90.84 | 1843 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.08 | -29.78 | -90.11 | 2156 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.52 | -23.84 | -84.61 | 1730 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -41.79 | -97.90 | 3310 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.11 | -40.87 | -96.12 | 3201 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.41 | -31.51 | -92.48 | 2115 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.55 | -28.72 | -79.59 | 1494 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -51.54 | -99.74 | 6268 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.47 | -8.30 | -53.90 | 494 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.85 | -31.92 | -92.86 | 2422 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.25 | -32.02 | -93.26 | 2933 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -55.90 | -99.79 | 5839 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.55 | -36.11 | -92.57 | 2131 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.02 | -18.85 | -51.33 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.66 | -23.32 | -82.69 | 1768 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.29 | -11.39 | -59.41 | 1141 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -45.60 | -96.78 | 3031 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.72 | -3.31 | -40.98 | 223 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.02 | -7.24 | -48.44 | 495 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -52.01 | -99.18 | 5084 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.95 | -21.22 | -70.97 | 1197 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.42 | -36.70 | -94.43 | 2620 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.06 | -4.40 | -44.59 | 257 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.52 | -4.77 | -41.31 | 426 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.79 | -28.19 | -82.80 | 1545 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.90 | -99.75 | 6376 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.62 | -28.75 | -92.67 | 2513 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.02 | -21.12 | -86.11 | 2047 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.97 | -28.77 | -92.04 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -45.86 | -98.36 | 4019 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.63 | -40.15 | -90.63 | 2193 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.05 | -27.69 | -67.06 | 763 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.61 | -19.65 | -67.68 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.19 | -16.42 | -86.29 | 1877 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -43.37 | -98.28 | 4417 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.03 | -99.92 | 7888 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.23 | -5.30 | -44.83 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-14T17:30 | MACD cross · 1h | sell | SOXL | 3.23 | -0.03 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | QQQ | 5.72 | -0.04 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | NVDA | 4.61 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | META | 3.33 | -0.07 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | LABU | 4.23 | -0.10 | Kill switch: down 50% from peak |
| 2026-12-14T17:30 | MACD cross · 1h | sell | IWM | 1.19 | -0.01 | Kill switch: down 50% from peak |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 19:40:05.000126+00:00 -> 2026-12-14 19:50:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
