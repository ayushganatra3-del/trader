# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T14:55:05.000158+00:00 · 121643 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.79 (-24.21%)

Closed trades 394, win rate 40.4%, fees £9.53, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.15 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: <urlopen error timed out> |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 15033 decisions in 2658 calls, $0.2051 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T14:55 | 1 / 16 / 13 | cash |  |
| Breezy | 2026-12-31T14:55 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-31T14:55 | 2 / 22 / 6 | COIN 51% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.70 | 21.70 | 0 | — | 7.68 | 2.54 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 14.55 | 3.16 | -4.02 | 15 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.24 | 5.24 | 42 | 54.8 | 2.45 | 0.54 | -20.87 | 26 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -2.52 | -0.50 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.48 | 3.28 | -3.76 | 196 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.38 | 0.38 | 0 | — | -0.06 | 0.14 | -11.14 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.31 | -4.17 | 20 |
| 10 | Copy: Insider buying | copy | 98.69 | -1.31 | 97 | 45.4 | 13.69 | 2.13 | -12.34 | 76 |
| 11 | Hold SPY | benchmark | 98.44 | -1.56 | 0 | — | -4.27 | -0.89 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.21 | -5.71 | -6.43 | 41 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 14 | Copy: Congress Democrats (NANC) | copy | 95.02 | -4.98 | 0 | — | -4.89 | -0.86 | -12.89 | 1 |
| 15 | Agent (rotation) | meta | 94.67 | -5.33 | 420 | 35.7 | 5.91 | 1.63 | -7.47 | 214 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.10 | -8.90 | 66 | 25.8 | -8.41 | -0.99 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.73 | -5.56 | -6.06 | 13 |
| 19 | Opening range 30m | breakout | 83.46 | -16.54 | 720 | 36.0 | -6.26 | -1.76 | -11.06 | 457 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -9.25 | -2.43 | -12.74 | 70 |
| 22 | Agent (aggressive) | meta | 80.72 | -19.28 | 183 | 42.6 | -2.21 | -0.62 | -7.24 | 87 |
| 23 | Daily: Bullish score | daily | 80.00 | -20.00 | 28 | 21.4 | -10.93 | -2.84 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 79.49 | -20.51 | 169 | 21.3 | -12.38 | -4.47 | -14.06 | 59 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.60 | -22.40 | 3 | 0.0 | -7.85 | -0.72 | -23.39 | 1 |
| 26 | Parabolic SAR · 1h | trend | 77.08 | -22.92 | 343 | 29.4 | -16.48 | -2.57 | -26.56 | 198 |
| 27 | Agent | meta | 75.79 | -24.21 | 394 | 40.4 | -16.11 | -3.33 | -19.16 | 200 |
| 28 | VWAP reversion · 1h | reversion | 74.06 | -25.94 | 266 | 40.6 | -21.59 | -3.85 | -22.60 | 134 |
| 29 | Opening range 15m | breakout | 71.30 | -28.70 | 930 | 33.8 | -15.55 | -4.23 | -16.40 | 602 |
| 30 | Keltner breakout · 1h | breakout | 70.07 | -29.93 | 237 | 28.7 | -24.61 | -5.23 | -26.69 | 170 |
| 31 | ADX DI cross · 1h | trend | 69.60 | -30.40 | 392 | 23.0 | -26.94 | -4.55 | -32.26 | 277 |
| 32 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -21.55 | -3.15 | -27.99 | 31 |
| 33 | Volume breakout · 1h | breakout | 68.66 | -31.34 | 292 | 33.6 | -19.94 | -6.70 | -21.37 | 64 |
| 34 | RSI momentum · 1h | momentum | 67.97 | -32.03 | 294 | 22.1 | -24.34 | -4.30 | -30.22 | 174 |
| 35 | Supertrend · 1h | trend | 66.90 | -33.10 | 324 | 26.5 | -19.65 | -3.24 | -26.13 | 188 |
| 36 | Bollinger breakout · 1h | breakout | 66.66 | -33.34 | 334 | 27.8 | -24.25 | -4.61 | -29.03 | 213 |
| 37 | Ichimoku · 1h | trend | 66.64 | -33.36 | 172 | 17.4 | -14.40 | -3.58 | -20.66 | 91 |
| 38 | Donchian 55/20 · 1h | breakout | 65.98 | -34.02 | 154 | 16.2 | -24.91 | -5.88 | -26.71 | 97 |
| 39 | Hold BTC | benchmark | 65.47 | -34.53 | 7 | 14.3 | -34.85 | -3.25 | -49.18 | 1 |
| 40 | Max aggression: 1-day momentum | meta | 64.87 | -35.13 | 53 | 30.2 | -26.47 | -0.68 | -55.29 | 36 |
| 41 | Connors RSI(2) · 1h | reversion | 63.85 | -36.15 | 390 | 37.9 | -17.22 | -9.23 | -17.68 | 135 |
| 42 | Donchian 20/10 · 1h | breakout | 62.87 | -37.13 | 292 | 23.6 | -25.11 | -4.64 | -28.41 | 192 |
| 43 | MACD zero-line · 1h | trend | 61.39 | -38.61 | 290 | 25.9 | -22.65 | -4.82 | -24.12 | 160 |
| 44 | Stochastic reversion · 1h | reversion | 60.69 | -39.31 | 666 | 39.5 | -31.86 | -3.24 | -36.36 | 433 |
| 45 | EMA 20/50 cross · 1h | trend | 59.89 | -40.11 | 194 | 11.3 | -28.31 | -6.18 | -29.10 | 117 |
| 46 | Max aggression: 5-day momentum | meta | 59.19 | -40.81 | 41 | 36.6 | -45.02 | -1.52 | -58.72 | 24 |
| 47 | Heikin-Ashi · 1h | trend | 58.83 | -41.17 | 847 | 26.8 | -35.08 | -5.14 | -37.87 | 600 |
| 48 | Triple EMA stack · 1h | trend | 58.40 | -41.60 | 278 | 17.3 | -28.72 | -5.92 | -30.92 | 158 |
| 49 | ROC + volume · 1h | momentum | 58.36 | -41.64 | 709 | 29.5 | -30.50 | -4.72 | -34.72 | 319 |
| 50 | EMA 9/21 cross · 1h | trend | 58.14 | -41.86 | 439 | 17.5 | -22.89 | -3.96 | -29.53 | 249 |
| 51 | OBV trend · 1h | momentum | 56.67 | -43.33 | 547 | 21.6 | -35.51 | -7.53 | -37.38 | 248 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.83 | -7.81 | -56.27 | 609 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.49 | -7.76 | -52.52 | 584 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.64 | -31.91 | -98.64 | 5264 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.02 | -24.70 | -83.34 | 1341 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.47 | -36.50 | -92.48 | 2243 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.17 | -22.07 | -88.47 | 1771 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.18 | -25.57 | -88.44 | 2139 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.84 | -22.73 | -82.84 | 1779 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.31 | -36.14 | -97.31 | 3199 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.54 | -36.52 | -95.55 | 3215 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.68 | -30.01 | -91.68 | 2269 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.51 | -27.86 | -79.51 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -44.43 | -99.63 | 5952 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -37.47 | -5.02 | -44.47 | 471 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.96 | -25.38 | -90.13 | 2324 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.51 | -34.92 | -93.51 | 2989 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -48.61 | -99.68 | 5669 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.48 | -32.35 | -91.49 | 2079 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.88 | -23.02 | -54.06 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.39 | -23.04 | -83.63 | 1896 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -53.28 | -8.76 | -53.66 | 1124 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.58 | -40.79 | -95.59 | 3003 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.90 | -4.65 | -43.60 | 210 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -40.79 | -5.29 | -45.54 | 460 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -98.99 | -45.38 | -98.99 | 4833 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.12 | -19.01 | -68.32 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.69 | -32.24 | -92.79 | 2587 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.35 | -3.82 | -39.68 | 399 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.11 | -4.95 | -46.29 | 231 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.71 | -24.38 | -80.49 | 1537 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -46.13 | -99.63 | 6074 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.45 | -27.35 | -92.48 | 2381 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.32 | -22.59 | -86.34 | 1920 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.11 | -27.09 | -91.12 | 2062 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.98 | -39.77 | -97.98 | 3853 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.48 | -33.15 | -89.89 | 2194 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.20 | -21.05 | -63.43 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -60.15 | -14.45 | -60.89 | 1071 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.93 | -15.92 | -86.18 | 1856 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -41.37 | -97.97 | 4228 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -91.67 | -99.89 | 7695 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.16 | -5.54 | -40.50 | 188 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.69 | -4.67 | -42.35 | 236 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T14:55 | Day trade: Stocks in Play ORB | sell | MSTR | 23.94 | -0.07 | target is flat |
| 2026-12-31T14:50 | Agent (rotation) | sell | BITX | 7.79 | -0.11 | selected signal exited |
| 2026-12-31T14:50 | Day trade: Stocks in Play ORB | buy | MSTR | 24.02 | — | entry |
| 2026-12-31T14:50 | Day trade: Stocks in Play ORB | sell | BITX | 23.76 | -0.33 | target is flat |
| 2026-12-31T14:50 | RSI momentum · 1h | sell | XRP-USD | 8.50 | -0.08 | stop-loss |
| 2026-12-31T14:50 | EMA 9/21 cross · 1h | sell | XRP-USD | 3.53 | -0.03 | stop-loss |
| 2026-12-31T14:50 | Gap and go | sell | BITX | 25.30 | -0.35 | exit signal |
| 2026-12-31T14:45 | Stochastic reversion · 1h | buy | TECL | 1.43 | — | entry |
| 2026-12-31T14:45 | Stochastic reversion · 1h | buy | MSFT | 4.05 | — | entry |
| 2026-12-31T14:45 | Stochastic reversion · 1h | sell | IWM | 5.45 | -0.06 | stop-loss |
| 2026-12-31T14:45 | VWAP reversion · 1h | buy | SOXL | 8.51 | — | rebalance up |
| 2026-12-31T14:45 | VWAP reversion · 1h | buy | MSTR | 7.46 | — | rebalance up |
| 2026-12-31T14:45 | VWAP reversion · 1h | buy | META | 8.26 | — | rebalance up |
| 2026-12-31T14:45 | VWAP reversion · 1h | buy | COIN | 7.75 | — | rebalance up |
| 2026-12-31T14:45 | VWAP reversion · 1h | sell | TNA | 12.29 | -0.16 | stop-loss |
| 2026-12-31T14:45 | VWAP reversion · 1h | sell | IWM | 10.27 | -0.09 | stop-loss |
| 2026-12-31T14:40 | Agent (rotation) | buy | BITX | 7.90 | — | entry |
| 2026-12-31T14:40 | Day trade: Stocks in Play ORB | buy | BITX | 24.10 | — | entry |
| 2026-12-31T14:40 | Stochastic reversion · 1h | buy | META | 3.81 | — | entry |
| 2026-12-31T14:40 | Stochastic reversion · 1h | sell | TNA | 3.29 | -0.07 | stop-loss |
| 2026-12-31T14:40 | OBV trend · 1h | buy | XRP-USD | 2.88 | — | rebalance up |
| 2026-12-31T14:40 | OBV trend · 1h | sell | QQQ | 5.70 | -0.01 | target is flat |
| 2026-12-31T14:40 | Gap and go | buy | BITX | 25.66 | — | entry signal |
| 2026-12-31T14:35 | Max aggression: 5-day momentum | buy | ETHU | 60.11 | — | entry |
| 2026-12-31T14:35 | Max aggression: 5-day momentum | sell | SQQQ | 60.11 | 2.48 | target is flat |
| 2026-12-31T14:35 | Max aggression: 1-day momentum | buy | BITX | 65.60 | — | entry |
| 2026-12-31T14:35 | Max aggression: 1-day momentum | sell | ETHU | 65.60 | 4.56 | target is flat |
| 2026-12-31T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 90.83 | — | entry |
| 2026-12-31T14:35 | Agent | buy | MSFT | 15.16 | — | following Stochastic reversion · 1h |
| 2026-12-31T14:35 | Agent | sell | AMD | 15.14 | -0.01 | selected signal exited |
| 2026-12-31T14:35 | Daily: Momentum burst | sell | MSTR | 17.98 | 0.94 | target is flat |
| 2026-12-31T14:35 | VWAP reversion · 1h | buy | TNA | 12.45 | — | entry |
| 2026-12-31T14:35 | VWAP reversion · 1h | sell | TSLA | 10.45 | 0.17 | target is flat |
| 2026-12-31T14:35 | VWAP reversion · 1h | sell | ETHU | 11.43 | 1.10 | target is flat |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | buy | AMD | 8.90 | — | rebalance up |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | sell | UPRO | 7.95 | -0.08 | target is flat |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | sell | TQQQ | 7.91 | -0.10 | target is flat |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | sell | SPY | 7.10 | -0.01 | target is flat |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | sell | QQQ | 8.01 | -0.03 | target is flat |
| 2026-12-31T14:35 | Connors RSI(2) · 1h | sell | META | 8.01 | -0.04 | target is flat |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
