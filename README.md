# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T20:50:05.000133+00:00 · 79523 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.56 (-25.44%)

Closed trades 262, win rate 34.7%, fees £7.07, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.25 | +0.41 |
| TNA | 14.89 | +0.04 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-30 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-27)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 23.81 · last follow-through day 2026-11-11

Best bullish scores: AAPL 6.6, TSLA 6.2, SQQQ 6.0, LABU 3.9, META 3.7, PLTR 2.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 39468 decisions in 3216 calls, $0.4866 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T20:50 | 2 / 11 / 17 | cash |  |
| Breezy | 2026-11-30T20:50 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-11-30T20:50 | 4 / 22 / 4 | ETHU 73% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.83 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.39 | 16.39 | 0 | — | 15.47 | 5.24 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.90 | 5.90 | 0 | — | 7.25 | 2.01 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.43 | -0.57 | 231 | 32.0 | 1.80 | 0.66 | -6.92 | 212 |
| 8 | Copy: Insider buying | copy | 99.05 | -0.95 | 67 | 43.3 | 6.75 | 1.37 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.27 | -2.73 | 0 | — | -2.19 | -0.33 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.90 | -3.10 | 242 | 29.8 | 4.26 | 1.40 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.87 | -3.13 | 0 | — | -4.48 | -1.08 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 96.20 | -3.80 | 26 | 19.2 | -2.51 | -1.90 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.07 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.60 | -2.88 | -3.52 | 51 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.17 | -7.83 | 0 | — | -9.52 | -1.98 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.46 | -9.54 | 118 | 23.7 | -3.63 | -3.12 | -6.01 | 17 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 19 | Opening range 30m | breakout | 89.07 | -10.93 | 507 | 34.9 | -4.65 | -1.33 | -12.92 | 539 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.14 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.35 | -16.65 | 20 | 20.0 | -17.02 | -3.81 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.23 | -17.77 | 193 | 40.4 | -14.73 | -2.81 | -20.49 | 150 |
| 24 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.24 | -6.17 | -17.22 | 68 |
| 25 | Opening range 15m | breakout | 80.77 | -19.23 | 636 | 32.7 | -14.47 | -3.92 | -22.07 | 660 |
| 26 | Max aggression: 5-day momentum | meta | 80.09 | -19.91 | 28 | 39.3 | -49.00 | -2.29 | -67.33 | 22 |
| 27 | Parabolic SAR · 1h | trend | 77.26 | -22.74 | 224 | 27.2 | -28.78 | -7.10 | -30.61 | 184 |
| 28 | Volume breakout · 1h | breakout | 76.97 | -23.03 | 184 | 30.4 | -19.52 | -8.88 | -20.17 | 63 |
| 29 | Agent (aggressive) | meta | 75.52 | -24.48 | 119 | 32.8 | -13.63 | -3.88 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.63 | -6.53 | -14.83 | 61 |
| 31 | Agent | meta | 74.56 | -25.44 | 262 | 34.7 | -26.14 | -5.89 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 74.07 | -25.93 | 147 | 23.8 | -22.81 | -5.68 | -25.08 | 141 |
| 33 | Donchian 55/20 · 1h | breakout | 73.73 | -26.27 | 93 | 12.9 | -28.19 | -7.44 | -29.23 | 75 |
| 34 | Ichimoku · 1h | trend | 73.23 | -26.77 | 121 | 14.9 | -26.56 | -6.60 | -28.66 | 97 |
| 35 | Daily: Momentum burst | daily | 72.40 | -27.60 | 31 | 16.1 | -30.95 | -4.19 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.35 | -27.65 | 3 | 0.0 | -20.40 | -2.34 | -33.66 | 1 |
| 37 | Max aggression: 1-day momentum | meta | 72.33 | -27.67 | 35 | 28.6 | -51.14 | -2.99 | -63.62 | 36 |
| 38 | ADX DI cross · 1h | trend | 71.94 | -28.06 | 276 | 19.6 | -35.96 | -6.65 | -38.60 | 283 |
| 39 | Supertrend · 1h | trend | 68.73 | -31.27 | 225 | 18.7 | -36.16 | -6.85 | -40.09 | 214 |
| 40 | Bollinger breakout · 1h | breakout | 68.00 | -32.00 | 221 | 23.1 | -30.36 | -8.09 | -32.04 | 199 |
| 41 | Stochastic reversion · 1h | reversion | 67.73 | -32.27 | 429 | 40.3 | -30.35 | -3.07 | -41.91 | 417 |
| 42 | Hold BTC | benchmark | 67.64 | -32.36 | 3 | 0.0 | -30.50 | -5.40 | -36.10 | 1 |
| 43 | OBV trend · 1h | momentum | 65.50 | -34.50 | 342 | 19.3 | -36.23 | -9.10 | -37.88 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.49 | -34.51 | 206 | 16.5 | -31.27 | -8.13 | -33.66 | 188 |
| 45 | RSI momentum · 1h | momentum | 64.53 | -35.47 | 208 | 15.4 | -39.02 | -8.39 | -41.02 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 63.83 | -36.17 | 188 | 17.0 | -35.73 | -7.68 | -39.81 | 195 |
| 47 | EMA 20/50 cross · 1h | trend | 63.63 | -36.37 | 138 | 9.4 | -35.15 | -9.99 | -36.18 | 115 |
| 48 | Triple EMA stack · 1h | trend | 63.50 | -36.50 | 181 | 14.9 | -37.78 | -9.41 | -39.29 | 152 |
| 49 | ROC + volume · 1h | momentum | 62.59 | -37.41 | 479 | 26.7 | -35.13 | -6.63 | -37.33 | 330 |
| 50 | Heikin-Ashi · 1h | trend | 62.37 | -37.63 | 591 | 23.2 | -43.78 | -8.29 | -47.48 | 613 |
| 51 | MFI reversion · 1h | reversion | 61.71 | -38.29 | 542 | 33.9 | -37.53 | -5.85 | -39.22 | 187 |
| 52 | EMA 9/21 cross · 1h | trend | 59.59 | -40.41 | 323 | 12.7 | -40.79 | -8.82 | -44.77 | 302 |
| 53 | MACD cross · 1h | trend | 58.99 | -41.01 | 506 | 21.1 | -48.75 | -9.10 | -52.91 | 492 |
| 54 | Agent (ML meta-label) | meta | 55.16 | -44.84 | 2089 | 25.6 | -23.07 | -2.89 | -29.97 | 297 |
| 55 | CCI reversion · 1h | reversion | 53.62 | -46.38 | 485 | 39.2 | -50.13 | -7.98 | -54.35 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.99 | -47.01 | 1149 | 22.2 | -56.55 | -11.43 | -59.04 | 1149 |
| 57 | Bollinger reversion · 1h | reversion | 51.56 | -48.44 | 419 | 36.3 | -40.20 | -4.92 | -44.76 | 428 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.69 | -9.51 | -57.81 | 682 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.22 | -9.06 | -58.80 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.52 | -98.92 | 5294 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.14 | -31.61 | -83.17 | 1380 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.47 | -41.91 | -93.53 | 2341 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.43 | -29.04 | -89.48 | 1835 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.61 | -32.63 | -89.82 | 2170 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.16 | -25.03 | -87.21 | 1881 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -46.43 | -98.01 | 3329 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.42 | -46.18 | -96.43 | 3298 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -32.98 | -92.75 | 2091 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.67 | -32.07 | -81.23 | 1521 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.33 | -99.68 | 6168 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.00 | -33.94 | -92.10 | 2426 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.08 | -35.87 | -94.11 | 3078 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.96 | -99.79 | 5987 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.95 | -42.07 | -92.95 | 2190 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.03 | -18.67 | -49.82 | 647 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.83 | -22.15 | -77.24 | 1590 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.14 | -48.23 | -97.17 | 3168 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.04 | -59.73 | -99.04 | 5016 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.98 | -23.15 | -69.05 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -41.41 | -94.10 | 2614 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.47 | -5.67 | -51.47 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.25 | -29.45 | -82.76 | 1603 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -70.36 | -99.72 | 6373 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.66 | -31.76 | -91.69 | 2452 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.57 | -20.66 | -83.64 | 1963 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.75 | -33.74 | -91.77 | 2121 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -48.95 | -98.10 | 3968 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.39 | -43.36 | -89.39 | 2162 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.77 | -28.23 | -66.87 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.92 | -23.70 | -70.83 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.40 | -19.37 | -84.52 | 1806 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.27 | -97.89 | 4298 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.44 | -99.93 | 8141 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.13 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T20:50 | MFI reversion · 1h | buy | MSTR | 3.13 | — | rebalance up |
| 2026-11-30T20:50 | MFI reversion · 1h | sell | BTC-USD | 9.45 | -0.04 | target is flat |
| 2026-11-30T20:45 | Agent (ML meta-label) | buy | SOXL | 13.82 | — | entry |
| 2026-11-30T20:45 | MFI reversion · 1h | buy | BTC-USD | 3.11 | — | rebalance up |
| 2026-11-30T20:45 | MFI reversion · 1h | sell | ETHU | 3.11 | -0.16 | rebalance down |
| 2026-11-30T20:30 | Connors RSI(2) · 1h | sell | SQQQ | 18.92 | 0.12 | exit signal |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | IWM | 3.36 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | GOOGL | 4.16 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | AMZN | 4.16 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | sell | MSTR | 5.80 | -0.18 | exit signal |
| 2026-11-30T20:30 | ROC + volume · 1h | sell | COIN | 5.88 | -0.11 | exit signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | buy | LABU | 4.41 | — | entry signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | buy | IWM | 4.41 | — | entry signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | buy | AAPL | 4.41 | — | entry signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | sell | TQQQ | 4.08 | 0.03 | exit signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | sell | SOXL | 3.98 | -0.01 | exit signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | sell | NVDA | 4.03 | 0.00 | exit signal |
| 2026-11-30T20:30 | Heikin-Ashi · 1h | buy | AMZN | 4.12 | — | rebalance up |
| 2026-11-30T20:30 | Heikin-Ashi · 1h | sell | TECL | 6.21 | 0.27 | exit signal |
| 2026-11-30T20:30 | Heikin-Ashi · 1h | sell | SOXL | 3.30 | 0.54 | exit signal |
| 2026-11-30T20:30 | Heikin-Ashi · 1h | sell | NVDA | 5.40 | -0.05 | exit signal |
| 2026-11-30T20:30 | EMA 20/50 cross · 1h | buy | QQQ | 7.05 | — | entry signal |
| 2026-11-30T20:30 | EMA 20/50 cross · 1h | sell | META | 3.49 | -0.02 | rebalance down |
| 2026-11-30T20:30 | EMA 20/50 cross · 1h | sell | IWM | 3.56 | -0.01 | rebalance down |
| 2026-11-30T20:30 | EMA 9/21 cross · 1h | buy | UPRO | 3.72 | — | entry |
| 2026-11-30T20:30 | EMA 9/21 cross · 1h | sell | COIN | 4.82 | -0.19 | exit signal |
| 2026-11-30T20:26 | MFI reversion · 1h | buy | BTC-USD | 3.07 | — | rebalance up |
| 2026-11-30T20:26 | MFI reversion · 1h | sell | MSTR | 3.07 | -0.05 | rebalance down |
| 2026-11-30T20:25 | MFI reversion · 1h | buy | BTC-USD | 3.31 | — | entry |
| 2026-11-30T20:25 | MFI reversion · 1h | buy | AMZN | 12.28 | — | entry |
| 2026-11-30T20:25 | Volume breakout · 1h | buy | SOXL | 18.47 | — | entry |
| 2026-11-30T20:20 | Agent (aggressive) | buy | TNA | 37.71 | — | following Triple EMA stack |
| 2026-11-30T20:20 | Agent | buy | TNA | 14.85 | — | following Triple EMA stack |
| 2026-11-30T20:20 | MFI reversion · 1h | sell | BTC-USD | 15.27 | -0.08 | target is flat |
| 2026-11-30T20:15 | MFI reversion · 1h | buy | BTC-USD | 15.35 | — | entry |
| 2026-11-30T20:10 | MFI reversion · 1h | sell | BTC-USD | 15.32 | -0.14 | target is flat |
| 2026-11-30T20:05 | Agent (ML meta-label) | sell | SOXL | 13.84 | 0.03 | selected signal exited |
| 2026-11-30T20:01 | Agent (ML meta-label) | buy | SOXL | 13.81 | — | entry |
| 2026-11-30T19:55 | Agent (aggressive) | sell | MSFT | 37.64 | -0.03 | selected signal exited |
| 2026-11-30T19:55 | Agent | sell | MSFT | 14.83 | -0.01 | selected signal exited |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 20:50:05.000133+00:00 -> 2026-11-30 21:00:05.000133+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
