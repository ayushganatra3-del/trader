# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T17:50:05.000128+00:00 · 100444 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.53 (-24.48%)

Closed trades 345, win rate 39.1%, fees £8.71, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| ETHU | 30.43 | +0.23 |
| SQQQ | 14.98 | -0.12 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 30750 decisions in 3180 calls, $0.3890 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T17:50 | 4 / 19 / 7 | UPRO 17% |  |
| Breezy | 2026-12-16T17:50 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-16T17:50 | 6 / 23 / 1 | ETHU 69% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.06 | 15.06 | 0 | — | 5.67 | 2.07 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.18 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 103.13 | 3.13 | 35 | 54.3 | 0.82 | 0.32 | -20.29 | 26 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.76 | 3.28 | -4.07 | 205 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.35 | -0.65 | 0 | — | -5.24 | -1.02 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.70 | -3.30 | 0 | — | -3.00 | -0.47 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.78 | -4.22 | 82 | 45.1 | -2.90 | -0.28 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.90 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.77 | -6.22 | 0 | — | -9.98 | -2.47 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.54 | -9.46 | 345 | 31.9 | -5.12 | -1.60 | -9.59 | 210 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.85 | -10.15 | 220 | 31.4 | -7.94 | -6.87 | -7.94 | 42 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.52 | -10.48 | 0 | — | -12.58 | -2.57 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.55 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.15 | -14.85 | 134 | 22.4 | -10.14 | -7.81 | -10.18 | 23 |
| 20 | Opening range 30m | breakout | 84.61 | -15.39 | 610 | 34.8 | -6.36 | -1.87 | -10.11 | 489 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.48 | -1.28 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.04 | -18.96 | 158 | 41.1 | -3.37 | -0.85 | -11.73 | 91 |
| 23 | Squeeze breakout · 1h | breakout | 80.04 | -19.96 | 101 | 19.8 | -15.24 | -5.47 | -15.56 | 61 |
| 24 | Daily: Bullish score | daily | 79.49 | -20.50 | 27 | 22.2 | -14.62 | -3.69 | -15.43 | 18 |
| 25 | Agent | meta | 75.53 | -24.48 | 345 | 39.1 | -18.87 | -3.96 | -23.45 | 217 |
| 26 | Opening range 15m | breakout | 74.06 | -25.94 | 799 | 32.4 | -16.86 | -4.65 | -18.79 | 641 |
| 27 | VWAP reversion · 1h | reversion | 73.06 | -26.94 | 235 | 39.6 | -23.69 | -4.26 | -24.36 | 137 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.53 | -27.47 | 3 | 0.0 | -17.95 | -2.04 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.17 | -27.83 | 238 | 34.0 | -19.33 | -8.48 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 68.59 | -31.41 | 287 | 28.9 | -31.69 | -6.78 | -33.64 | 194 |
| 32 | Donchian 55/20 · 1h | breakout | 68.22 | -31.78 | 120 | 13.3 | -31.94 | -8.27 | -32.88 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.79 | -32.20 | 182 | 24.7 | -30.94 | -7.19 | -31.55 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.35 | -6.92 | -27.51 | 95 |
| 35 | Daily: Momentum burst | daily | 65.18 | -34.82 | 40 | 15.0 | -36.52 | -4.91 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.90 | -35.10 | 345 | 20.3 | -42.37 | -7.55 | -43.22 | 283 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -58.94 | -3.54 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.87 | -38.13 | 274 | 21.5 | -35.38 | -6.16 | -37.66 | 190 |
| 39 | Bollinger breakout · 1h | breakout | 61.16 | -38.84 | 266 | 24.8 | -36.18 | -8.97 | -37.40 | 187 |
| 40 | MACD zero-line · 1h | trend | 60.30 | -39.70 | 246 | 21.5 | -29.94 | -7.04 | -30.21 | 169 |
| 41 | Max aggression: 5-day momentum ⏸ | meta | 59.60 | -40.40 | 36 | 33.3 | -68.40 | -3.74 | -70.70 | 24 |
| 42 | RSI momentum · 1h | momentum | 59.47 | -40.53 | 251 | 16.7 | -39.34 | -8.14 | -39.63 | 179 |
| 43 | EMA 20/50 cross · 1h | trend | 59.06 | -40.94 | 172 | 9.9 | -39.91 | -7.82 | -40.17 | 110 |
| 44 | Donchian 20/10 · 1h | breakout | 58.68 | -41.32 | 237 | 19.4 | -37.48 | -7.40 | -38.73 | 173 |
| 45 | Stochastic reversion · 1h | reversion | 58.33 | -41.67 | 571 | 35.4 | -40.72 | -4.40 | -41.87 | 449 |
| 46 | Triple EMA stack · 1h | trend | 55.53 | -44.47 | 226 | 13.7 | -39.73 | -8.30 | -39.85 | 147 |
| 47 | Hold BTC | benchmark | 55.35 | -44.65 | 7 | 14.3 | -47.97 | -5.59 | -51.56 | 1 |
| 48 | Heikin-Ashi · 1h | trend | 55.28 | -44.72 | 734 | 24.4 | -45.42 | -8.00 | -45.66 | 601 |
| 49 | OBV trend · 1h | momentum | 54.39 | -45.60 | 438 | 18.9 | -46.02 | -9.46 | -46.24 | 204 |
| 50 | ROC + volume · 1h | momentum | 52.98 | -47.02 | 578 | 26.8 | -43.95 | -8.09 | -44.41 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 52.63 | -47.37 | 383 | 13.3 | -42.84 | -8.77 | -42.87 | 275 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.29 | -10.26 | -61.78 | 663 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.14 | -9.39 | -57.05 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -39.63 | -99.14 | 5436 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.44 | -30.19 | -84.56 | 1370 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.05 | -40.33 | -93.12 | 2252 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.55 | -27.01 | -90.61 | 1824 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.00 | -31.21 | -90.05 | 2121 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.39 | -24.68 | -84.50 | 1719 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -43.04 | -97.82 | 3296 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.17 | -42.81 | -96.20 | 3160 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.92 | -31.15 | -91.92 | 2047 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.54 | -29.54 | -79.70 | 1459 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.12 | -99.76 | 6256 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.40 | -8.58 | -54.86 | 491 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.49 | -32.08 | -92.53 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.09 | -33.07 | -93.12 | 2919 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.76 | -99.79 | 5825 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.18 | -92.53 | 2116 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.04 | -21.38 | -52.36 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.19 | -24.40 | -83.37 | 1775 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -63.30 | -12.28 | -63.49 | 1146 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.69 | -46.92 | -96.71 | 2994 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.82 | -4.39 | -45.40 | 230 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.47 | -7.25 | -48.41 | 482 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -53.60 | -99.24 | 5069 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.34 | -21.42 | -70.50 | 1177 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.36 | -37.99 | -94.39 | 2584 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.87 | -5.00 | -42.74 | 437 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.65 | -5.10 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.88 | -29.60 | -82.99 | 1519 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.69 | -99.77 | 6342 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.03 | -29.38 | -93.10 | 2548 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.34 | -22.49 | -87.45 | 2034 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.10 | -29.81 | -92.17 | 2132 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.95 | -98.44 | 4028 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.01 | -42.99 | -91.03 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.68 | -28.12 | -66.68 | 764 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.69 | -20.38 | -67.69 | 1051 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.28 | -16.89 | -87.43 | 1886 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.36 | -45.49 | -98.37 | 4392 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -97.07 | -99.92 | 7840 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.17 | -5.75 | -42.37 | 193 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.54 | -6.28 | -46.37 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T17:30 | Opening range 15m | buy | TNA | 1.63 | — | entry |
| 2026-12-16T17:30 | Opening range 15m | buy | IWM | 10.56 | — | entry |
| 2026-12-16T17:30 | Opening range 15m | sell | PLTR | 12.19 | -0.15 | exit signal |
| 2026-12-16T17:10 | Agent (aggressive) | buy | SQQQ | 40.68 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:10 | Agent | buy | SQQQ | 15.09 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T17:05 | Opening range 30m | buy | TNA | 11.47 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | buy | IWM | 12.09 | — | entry signal |
| 2026-12-16T17:05 | Opening range 30m | sell | UPRO | 9.13 | 0.02 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | SPY | 4.84 | -0.00 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | LABU | 4.79 | 0.00 | rebalance down |
| 2026-12-16T17:05 | Opening range 30m | sell | GOOGL | 4.80 | -0.00 | rebalance down |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | ETH-USD | 2.58 | — | entry signal |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | DOGE-USD | 2.77 | — | entry signal |
| 2026-12-16T17:00 | Stochastic reversion · 1h | buy | BTC-USD | 2.77 | — | entry signal |
| 2026-12-16T17:00 | VWAP reversion · 1h | buy | XRP-USD | 18.32 | — | entry signal |
| 2026-12-16T17:00 | VWAP reversion · 1h | buy | BTC-USD | 18.32 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | buy | PLTR | 12.69 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | buy | GOOGL | 16.89 | — | entry signal |
| 2026-12-16T16:55 | Opening range 30m | sell | SPY | 4.24 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 30m | sell | LABU | 4.58 | 0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | buy | PLTR | 12.34 | — | entry signal |
| 2026-12-16T16:55 | Opening range 15m | buy | GOOGL | 12.35 | — | entry signal |
| 2026-12-16T16:55 | Opening range 15m | sell | UPRO | 5.78 | -0.02 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | SQQQ | 6.21 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | SPY | 6.18 | -0.01 | rebalance down |
| 2026-12-16T16:55 | Opening range 15m | sell | LABU | 6.52 | 0.02 | rebalance down |
| 2026-12-16T16:50 | Agent | buy | ETHU | 15.14 | — | rebalance up |
| 2026-12-16T16:50 | Opening range 30m | buy | UPRO | 21.17 | — | entry signal |
| 2026-12-16T16:50 | Opening range 30m | buy | SPY | 21.17 | — | entry signal |
| 2026-12-16T16:50 | Opening range 30m | sell | SQQQ | 20.82 | -0.40 | stop-loss |
| 2026-12-16T16:50 | Opening range 15m | buy | UPRO | 18.20 | — | entry signal |
| 2026-12-16T16:50 | Opening range 15m | buy | SPY | 18.55 | — | entry signal |
| 2026-12-16T16:30 | Max aggression: 5-day momentum | sell | SOXL | 59.60 | -4.13 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-16T16:30 | Stochastic reversion · 1h | buy | MSTR | 3.60 | — | entry signal |
| 2026-12-16T16:30 | Donchian 20/10 · 1h | sell | TSLA | 14.69 | -0.05 | exit signal |
| 2026-12-16T16:30 | Heikin-Ashi · 1h | buy | AMD | 13.77 | — | entry signal |
| 2026-12-16T16:10 | Day trade: Open breakout · TQQQ/SQQQ | buy | SQQQ | 105.81 | — | entry |
| 2026-12-16T16:05 | Agent (aggressive) | sell | SQQQ | 40.85 | 0.86 | selected signal exited |
| 2026-12-16T16:05 | Agent | sell | SQQQ | 15.18 | 0.32 | selected signal exited |
| 2026-12-16T16:05 | Stochastic reversion · 1h | sell | GOOGL | 2.91 | -0.03 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 17:50:05.000128+00:00 -> 2026-12-16 18:00:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
