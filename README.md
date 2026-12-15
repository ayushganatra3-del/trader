# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T15:35:05.000174+00:00 · 98883 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.42 (-25.58%)

Closed trades 341, win rate 38.4%, fees £8.58, max drawdown -26.28%.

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

Today: 18639 decisions in 2775 calls, $0.2476 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T15:35 | 3 / 10 / 17 | cash |  |
| Breezy | 2026-12-15T15:35 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-15T15:35 | 5 / 17 / 8 | MSTR 60% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.79 | 13.79 | 0 | — | 6.40 | 1.91 | -6.62 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 6.20 | 1.06 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.79 | 3.29 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.50 | -0.50 | 0 | — | -4.93 | -0.90 | -8.62 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.09 | -2.91 | 0 | — | -2.60 | -0.39 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.48 | -3.52 | 81 | 45.7 | -0.20 | 0.15 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.13 | -3.87 | 33 | 24.2 | -0.32 | -0.20 | -4.14 | 21 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.94 | -3.12 | -3.90 | 1 |
| 12 | Hold SPY | benchmark | 93.25 | -6.75 | 0 | — | -9.78 | -2.39 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.23 | -8.77 | 341 | 32.3 | -3.74 | -1.00 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.20 | -10.80 | 55 | 23.6 | -12.81 | -1.71 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.11 | -10.89 | 0 | — | -12.36 | -2.57 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -11.45 | -3.07 | -11.42 | 1 |
| 19 | Opening range 30m | breakout | 85.97 | -14.03 | 600 | 35.0 | -2.31 | -0.57 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.38 | -14.62 | 133 | 21.8 | -8.14 | -6.58 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.10 | -5.65 | -16.10 | 62 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.53 | -20.47 | 27 | 22.2 | -16.16 | -3.97 | -17.01 | 19 |
| 25 | Opening range 15m | breakout | 75.23 | -24.77 | 788 | 32.5 | -13.39 | -3.47 | -17.63 | 646 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -19.16 | -4.02 | -23.45 | 207 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.16 | -8.48 | -19.40 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.85 | -28.15 | 3 | 0.0 | -17.50 | -1.90 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.37 | -30.63 | 286 | 29.0 | -29.45 | -6.17 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.25 | -31.75 | 120 | 13.3 | -31.57 | -7.95 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.03 | -6.99 | -30.49 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.68 | -34.32 | 342 | 20.5 | -41.48 | -7.04 | -42.64 | 294 |
| 36 | Daily: Momentum burst | daily | 65.28 | -34.72 | 40 | 15.0 | -36.87 | -5.01 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 65.16 | -34.84 | 43 | 27.9 | -58.32 | -3.54 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.26 | -35.74 | 34 | 35.3 | -64.92 | -3.30 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.71 | -37.29 | 272 | 21.7 | -38.21 | -6.57 | -38.83 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 61.35 | -38.65 | 265 | 24.5 | -36.31 | -8.97 | -37.20 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.19 | -7.79 | -33.19 | 179 |
| 42 | RSI momentum · 1h | momentum | 59.84 | -40.16 | 250 | 16.8 | -38.37 | -7.66 | -38.89 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 59.00 | -41.00 | 172 | 9.9 | -42.10 | -8.21 | -42.39 | 114 |
| 44 | Donchian 20/10 · 1h | breakout | 58.98 | -41.02 | 236 | 19.5 | -37.81 | -7.33 | -38.72 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.67 | -41.33 | 559 | 36.1 | -36.52 | -3.73 | -39.27 | 437 |
| 46 | Hold BTC | benchmark | 57.35 | -42.66 | 7 | 14.3 | -45.37 | -5.17 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.65 | -43.35 | 724 | 24.6 | -43.20 | -7.45 | -43.51 | 610 |
| 48 | Triple EMA stack · 1h | trend | 55.65 | -44.35 | 225 | 13.8 | -38.89 | -8.11 | -39.17 | 150 |
| 49 | OBV trend · 1h | momentum | 54.65 | -45.34 | 436 | 18.8 | -46.74 | -9.65 | -47.25 | 209 |
| 50 | ROC + volume · 1h | momentum | 54.07 | -45.93 | 573 | 26.9 | -40.76 | -7.26 | -41.63 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.52 | -46.48 | 380 | 13.4 | -39.35 | -7.47 | -40.78 | 287 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.79 | -9.99 | -60.98 | 656 |
| 53 | MFI reversion · 1h | reversion | 50.79 | -49.21 | 695 | 32.8 | -37.59 | -5.43 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.61 | -8.96 | -55.70 | 590 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.58 | -99.14 | 5423 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.84 | -29.52 | -83.85 | 1390 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.96 | -39.13 | -93.00 | 2286 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.34 | -26.37 | -90.47 | 1829 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.48 | -30.09 | -89.51 | 2142 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.78 | -24.78 | -84.86 | 1743 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.01 | -97.81 | 3293 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -40.45 | -95.90 | 3186 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.91 | -31.70 | -92.00 | 2084 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.29 | -28.79 | -79.32 | 1494 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.24 | -99.75 | 6244 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.78 | -8.40 | -53.91 | 492 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.54 | -31.97 | -92.57 | 2409 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.39 | -33.88 | -93.39 | 2948 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.05 | -99.79 | 5828 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -36.28 | -92.34 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.48 | -18.56 | -51.33 | 639 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.35 | -23.59 | -82.52 | 1765 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.07 | -11.53 | -59.14 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.45 | -96.78 | 3037 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.45 | -4.62 | -45.03 | 242 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.51 | -7.04 | -47.09 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.45 | -99.23 | 5082 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.38 | -21.38 | -70.38 | 1188 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.30 | -37.49 | -94.32 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.09 | -4.71 | -41.30 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.31 | -5.12 | -45.75 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.21 | -28.28 | -82.33 | 1533 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.91 | -99.76 | 6386 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.06 | -29.27 | -93.09 | 2537 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.54 | -21.22 | -86.70 | 2036 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.00 | -29.12 | -92.00 | 2125 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.39 | -47.82 | -98.39 | 4047 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.40 | -40.79 | -90.47 | 2192 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.48 | -28.16 | -66.51 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.42 | -19.43 | -66.89 | 1070 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.73 | -16.70 | -86.78 | 1881 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -45.19 | -98.30 | 4411 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -86.76 | -99.91 | 7859 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.32 | -5.27 | -41.99 | 266 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T15:30 | MFI reversion · 1h | buy | MSFT | 7.27 | — | entry signal |
| 2026-12-15T15:30 | MFI reversion · 1h | sell | TSLA | 6.51 | 0.11 | exit signal |
| 2026-12-15T15:30 | Stochastic reversion · 1h | buy | SPY | 1.06 | — | entry signal |
| 2026-12-15T15:30 | Stochastic reversion · 1h | buy | MSTR | 5.34 | — | entry signal |
| 2026-12-15T15:30 | Connors RSI(2) · 1h | sell | META | 18.47 | 0.28 | exit signal |
| 2026-12-15T15:30 | OBV trend · 1h | buy | META | 13.64 | — | entry signal |
| 2026-12-15T15:30 | RSI momentum · 1h | buy | TSLA | 14.96 | — | entry signal |
| 2026-12-15T15:30 | ROC + volume · 1h | buy | SQQQ | 13.52 | — | entry signal |
| 2026-12-15T15:30 | ROC + volume · 1h | buy | AMZN | 13.52 | — | entry signal |
| 2026-12-15T15:30 | Parabolic SAR · 1h | buy | AMZN | 17.33 | — | entry signal |
| 2026-12-15T15:15 | Stochastic reversion · 1h | sell | COIN | 6.40 | -0.27 | stop-loss |
| 2026-12-15T15:15 | Opening range 30m | buy | SQQQ | 21.51 | — | entry signal |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | TQQQ | 2.77 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | QQQ | 2.60 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | GOOGL | 2.61 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | sell | MSTR | 5.65 | -0.05 | target is flat |
| 2026-12-15T15:05 | MFI reversion · 1h | sell | DOGE-USD | 6.32 | -0.14 | stop-loss |
| 2026-12-15T15:05 | Opening range 15m | sell | ETHU | 18.41 | -0.42 | stop-loss |
| 2026-12-15T15:00 | Agent (rotation) | sell | TSLA | 7.57 | -0.05 | selected signal exited |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | buy | XRP-USD | 2.87 | — | rebalance up |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | SOL-USD | 11.37 | -0.04 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | BTC-USD | 11.21 | -0.11 | exit signal |
| 2026-12-15T15:00 | ADX DI cross · 1h | sell | XRP-USD | 16.11 | -0.23 | exit signal |
| 2026-12-15T15:00 | Gap and go | sell | TSLA | 25.31 | -0.18 | exit signal |
| 2026-12-15T14:55 | Opening range 15m | buy | ETHU | 18.83 | — | entry signal |
| 2026-12-15T14:50 | VWAP reversion · 1h | sell | META | 18.40 | 0.01 | target is flat |
| 2026-12-15T14:50 | Opening range 15m | buy | SQQQ | 18.84 | — | entry signal |
| 2026-12-15T14:45 | Agent (rotation) | buy | TSLA | 7.62 | — | entry |
| 2026-12-15T14:45 | Agent (rotation) | buy | BPRE | 3.81 | — | entry |
| 2026-12-15T14:45 | Copy: Insider buying | buy | BPRE | 1.21 | — | entry |
| 2026-12-15T14:45 | Volume breakout · 1h | sell | TSLA | 18.60 | 0.67 | target is flat |
| 2026-12-15T14:45 | OBV trend · 1h | buy | SQQQ | 13.57 | — | entry |
| 2026-12-15T14:45 | Gap and go | buy | TSLA | 25.49 | — | entry signal |
| 2026-12-15T14:40 | MFI reversion · 1h | buy | MSTR | 5.70 | — | entry |
| 2026-12-15T14:35 | Max aggression: 5-day momentum | buy | TSLA | 64.97 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 63.67 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | sell | TSLA | 63.67 | 1.59 | target is flat |
| 2026-12-15T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 87.15 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 15:35:05.000174+00:00 -> 2026-12-15 15:45:05.000174+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
