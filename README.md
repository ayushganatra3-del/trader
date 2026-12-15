# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T19:35:05.000148+00:00 · 99122 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.79 (-25.21%)

Closed trades 344, win rate 39.0%, fees £8.64, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 40185 decisions in 3492 calls, $0.4994 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T19:35 | 0 / 14 / 16 | cash |  |
| Breezy | 2026-12-15T19:35 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-15T19:35 | 4 / 24 / 2 | COIN 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.24 | 13.24 | 0 | — | 4.60 | 1.57 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 1.53 | 0.42 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.37 | 3.47 | -4.07 | 202 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.59 | -0.41 | 0 | — | -4.08 | -0.85 | -8.82 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.30 | -2.70 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.30 | -3.70 | 82 | 45.1 | -0.09 | 0.17 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.59 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.97 | -7.03 | 0 | — | -9.64 | -2.37 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.19 | -8.81 | 343 | 32.1 | -3.73 | -0.99 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.66 | -7.25 | -8.66 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.01 | -10.99 | 0 | — | -12.50 | -2.55 | -14.29 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.78 | -11.22 | 55 | 23.6 | -13.11 | -1.77 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -10.46 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.80 | -14.20 | 601 | 34.9 | -1.98 | -0.46 | -10.11 | 495 |
| 20 | Trend pullback · 1h | trend | 85.30 | -14.70 | 133 | 21.8 | -8.84 | -6.88 | -10.67 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.37 | -14.98 | 59 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.40 | -20.60 | 27 | 22.2 | -15.51 | -4.00 | -16.35 | 19 |
| 25 | Opening range 15m | breakout | 75.23 | -24.77 | 789 | 32.4 | -12.78 | -3.22 | -17.90 | 646 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.61 | -3.87 | -23.45 | 209 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.94 | -28.06 | 3 | 0.0 | -15.38 | -1.59 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.20 | -30.80 | 286 | 29.0 | -29.57 | -6.20 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.13 | -31.87 | 120 | 13.3 | -31.64 | -7.98 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.36 | -6.76 | -29.94 | 138 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.62 | -34.38 | 342 | 20.5 | -42.63 | -7.53 | -43.15 | 294 |
| 36 | Daily: Momentum burst | daily | 65.20 | -34.80 | 40 | 15.0 | -36.92 | -5.02 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 64.86 | -35.14 | 43 | 27.9 | -58.47 | -3.56 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 63.77 | -36.23 | 34 | 35.3 | -65.15 | -3.34 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.98 | -37.02 | 272 | 21.7 | -35.64 | -6.19 | -37.95 | 195 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.40 | -9.01 | -37.19 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -34.66 | -7.89 | -34.66 | 175 |
| 42 | RSI momentum · 1h | momentum | 59.65 | -40.35 | 250 | 16.8 | -38.73 | -7.80 | -39.08 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 58.97 | -41.03 | 172 | 9.9 | -42.13 | -8.23 | -42.41 | 115 |
| 44 | Donchian 20/10 · 1h | breakout | 58.83 | -41.17 | 236 | 19.5 | -38.03 | -7.40 | -38.82 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.73 | -41.27 | 561 | 36.0 | -36.98 | -3.82 | -39.42 | 438 |
| 46 | Hold BTC | benchmark | 58.23 | -41.77 | 7 | 14.3 | -44.43 | -5.02 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.31 | -43.69 | 727 | 24.5 | -43.28 | -7.51 | -43.58 | 612 |
| 48 | Triple EMA stack · 1h | trend | 55.62 | -44.38 | 225 | 13.8 | -38.70 | -8.24 | -38.96 | 150 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -46.31 | -9.59 | -46.48 | 206 |
| 50 | ROC + volume · 1h | momentum | 53.95 | -46.05 | 573 | 26.9 | -41.37 | -7.43 | -41.72 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.27 | -46.73 | 380 | 13.4 | -41.17 | -8.06 | -42.50 | 285 |
| 52 | MFI reversion · 1h | reversion | 51.02 | -48.98 | 704 | 32.5 | -36.41 | -5.18 | -41.02 | 187 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.14 | -9.92 | -61.68 | 670 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.58 | -9.27 | -56.49 | 594 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.88 | -99.16 | 5449 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.71 | -29.51 | -83.81 | 1379 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.01 | -39.82 | -93.03 | 2292 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.25 | -26.35 | -90.35 | 1828 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.43 | -30.22 | -89.49 | 2150 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.99 | -25.04 | -85.05 | 1754 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.56 | -97.81 | 3319 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -41.00 | -95.94 | 3184 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.13 | -32.18 | -92.15 | 2082 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.06 | -28.81 | -79.24 | 1493 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.38 | -99.74 | 6217 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.96 | -8.45 | -54.51 | 495 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.50 | -32.05 | -92.57 | 2413 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -34.10 | -93.40 | 2954 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.25 | -99.78 | 5845 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.30 | -36.74 | -92.30 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.73 | -19.63 | -51.33 | 629 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.78 | -23.87 | -82.97 | 1771 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.84 | -11.47 | -59.05 | 1159 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -48.56 | -96.82 | 3051 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.51 | -4.63 | -47.28 | 250 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.74 | -6.87 | -46.87 | 475 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.59 | -99.23 | 5070 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.60 | -21.52 | -70.63 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.33 | -37.85 | -94.35 | 2618 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.57 | -4.62 | -40.84 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.56 | -5.00 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.36 | -28.49 | -82.52 | 1540 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.99 | -99.76 | 6358 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.12 | -29.26 | -93.19 | 2531 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.36 | -21.30 | -86.72 | 2005 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.85 | -29.47 | -91.93 | 2097 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.79 | -98.39 | 4007 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.62 | -41.57 | -90.67 | 2194 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.94 | -28.06 | -67.07 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.99 | -19.87 | -67.38 | 1071 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.67 | -16.68 | -86.77 | 1868 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -45.30 | -98.32 | 4387 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.40 | -99.91 | 7867 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.87 | -4.90 | -44.18 | 280 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T19:30 | MFI reversion · 1h | buy | SQQQ | 5.15 | — | entry |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | SOL-USD | 2.55 | 0.03 | rebalance down |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | COIN | 2.60 | 0.02 | rebalance down |
| 2026-12-15T19:30 | Trend pullback · 1h | buy | META | 21.32 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | buy | AMD | 14.08 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | sell | PLTR | 13.99 | -0.14 | exit signal |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | SOL-USD | 4.13 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | ETH-USD | 4.09 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | COIN | 4.23 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | BTC-USD | 4.14 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | SQQQ | 8.44 | 0.03 | target is flat |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | MSTR | 6.30 | -0.06 | target is flat |
| 2026-12-15T19:10 | MFI reversion · 1h | buy | COIN | 4.49 | — | rebalance up |
| 2026-12-15T19:10 | MFI reversion · 1h | sell | GOOGL | 6.35 | -0.13 | target is flat |
| 2026-12-15T19:00 | ROC + volume · 1h | buy | SOL-USD | 8.16 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | buy | ETH-USD | 10.78 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | TSLA | 2.73 | 0.01 | rebalance down |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | SQQQ | 2.87 | 0.03 | rebalance down |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | XRP-USD | 15.82 | — | entry signal |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | ETH-USD | 16.34 | — | entry signal |
| 2026-12-15T18:45 | MFI reversion · 1h | buy | COIN | 3.98 | — | entry |
| 2026-12-15T18:40 | Agent (rotation) | sell | LOMA | 4.38 | -0.09 | selected signal exited |
| 2026-12-15T18:40 | Copy: Insider buying | buy | GLXY | 1.23 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | buy | BPRE | 10.80 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | sell | LOMA | 12.03 | -0.26 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | buy | SQQQ | 3.42 | — | rebalance up |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TSLA | 6.35 | -0.06 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TNA | 1.05 | -0.00 | target is flat |
| 2026-12-15T18:35 | Agent | sell | SQQQ | 15.07 | 0.14 | selected signal exited |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | TNA | 1.06 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | MSTR | 6.36 | — | entry signal |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | TSLA | 3.70 | -0.03 | rebalance down |
| 2026-12-15T18:30 | MFI reversion · 1h | sell | GOOGL | 3.72 | -0.07 | rebalance down |
| 2026-12-15T18:30 | OBV trend · 1h | sell | META | 13.57 | -0.07 | exit signal |
| 2026-12-15T18:30 | RSI momentum · 1h | buy | SQQQ | 14.89 | — | entry signal |
| 2026-12-15T18:30 | Heikin-Ashi · 1h | sell | META | 14.00 | -0.15 | exit signal |
| 2026-12-15T18:30 | Opening range 30m | sell | SQQQ | 4.32 | 0.01 | rebalance down |
| 2026-12-15T18:15 | Agent | buy | SQQQ | 14.93 | — | following Z-score reversion, RSI(14) reversion, CCI reversion, Candlestick reversal |
| 2026-12-15T18:15 | MFI reversion · 1h | buy | SQQQ | 4.99 | — | entry |
| 2026-12-15T18:05 | Opening range 30m | buy | ETHU | 12.98 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 19:35:05.000148+00:00 -> 2026-12-15 19:45:05.000148+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
