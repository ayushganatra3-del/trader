# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-09T20:00:05.000163+00:00 · 90590 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.27 (-24.73%)

Closed trades 314, win rate 37.6%, fees £8.06, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 15.11 | +0.08 |
| NVDA | 15.09 | +0.07 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-09 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 21.83 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 37533 decisions in 3147 calls, $0.4642 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-09T20:00 | 9 / 18 / 3 | AMD 16%, COIN 15%, SOXL 15%, TNA 15% |  |
| Breezy | 2026-12-09T20:00 | 0 / 30 / 0 | cash |  |
| Boozy | 2026-12-09T20:00 | 11 / 18 / 1 | COIN 79% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.54 | +2.90% | 12 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Stochastic reversion | AMZN | 2.10 | +1.05% | 11 |
| Connors RSI(2) | LABU | 2.07 | +6.95% | 15 |
| Stochastic reversion | LABU | 2.04 | +10.53% | 12 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 114.94 | 14.94 | 33 | 57.6 | 15.40 | 2.37 | -10.74 | 28 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 114.67 | 14.67 | 0 | — | 10.62 | 3.52 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 106.78 | 6.78 | 46 | 41.3 | 1.40 | 0.41 | -9.11 | 25 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.00 | 4.00 | 0 | — | 2.69 | 0.82 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.31 | 0.31 | 266 | 32.3 | 8.24 | 2.67 | -4.07 | 203 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.65 | -1.35 | 0 | — | -1.15 | -0.10 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.38 | -0.97 | -5.33 | 22 |
| 10 | Copy: Insider buying | copy | 95.88 | -4.12 | 77 | 48.1 | 3.49 | 0.74 | -13.09 | 71 |
| 11 | Hold SPY | benchmark | 95.24 | -4.76 | 0 | — | -7.16 | -1.80 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.54 | -4.28 | -6.05 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.93 | -7.07 | 205 | 32.7 | -6.14 | -7.30 | -6.54 | 41 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.41 | -7.59 | 52 | 25.0 | -8.10 | -1.02 | -22.19 | 43 |
| 15 | Agent (rotation) | meta | 90.91 | -9.09 | 325 | 32.9 | -2.83 | -0.68 | -8.52 | 236 |
| 16 | Copy: Congress Democrats (NANC) | copy | 90.86 | -9.14 | 0 | — | -11.44 | -2.36 | -16.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.98 | -4.28 | -17.31 | 1 |
| 19 | Trend pullback · 1h | trend | 87.13 | -12.87 | 129 | 22.5 | -4.74 | -3.77 | -6.78 | 22 |
| 20 | Opening range 30m | breakout | 85.57 | -14.43 | 577 | 35.0 | -3.75 | -0.98 | -10.11 | 502 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -14.24 | -5.13 | -14.79 | 59 |
| 23 | Daily: Bullish score | daily | 80.36 | -19.64 | 25 | 20.0 | -15.53 | -3.81 | -18.00 | 19 |
| 24 | Agent (aggressive) | meta | 79.73 | -20.27 | 144 | 38.9 | -6.45 | -1.65 | -11.99 | 93 |
| 25 | VWAP reversion · 1h | reversion | 76.46 | -23.54 | 210 | 40.0 | -22.62 | -4.05 | -25.67 | 147 |
| 26 | Opening range 15m | breakout | 75.97 | -24.03 | 753 | 32.8 | -15.75 | -4.11 | -17.40 | 667 |
| 27 | Max aggression: 5-day momentum | meta | 75.60 | -24.40 | 31 | 38.7 | -52.91 | -2.22 | -67.33 | 22 |
| 28 | Agent | meta | 75.27 | -24.73 | 314 | 37.6 | -22.41 | -4.76 | -24.24 | 223 |
| 29 | Parabolic SAR · 1h | trend | 72.89 | -27.11 | 270 | 30.4 | -28.37 | -6.06 | -29.88 | 196 |
| 30 | Connors RSI(2) · 1h | reversion | 72.75 | -27.25 | 276 | 39.5 | -16.87 | -6.87 | -18.01 | 72 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.58 | -27.42 | 3 | 0.0 | -20.37 | -2.34 | -30.17 | 1 |
| 32 | Volume breakout · 1h | breakout | 72.27 | -27.73 | 233 | 33.9 | -20.13 | -8.49 | -21.28 | 58 |
| 33 | ADX DI cross · 1h | trend | 70.53 | -29.47 | 323 | 21.4 | -38.24 | -6.61 | -39.04 | 308 |
| 34 | Ichimoku · 1h | trend | 70.23 | -29.77 | 138 | 15.2 | -27.70 | -6.84 | -28.20 | 100 |
| 35 | Max aggression: 1-day momentum | meta | 70.02 | -29.98 | 40 | 27.5 | -56.75 | -3.50 | -63.11 | 35 |
| 36 | Keltner breakout · 1h | breakout | 69.44 | -30.56 | 177 | 24.9 | -29.23 | -6.64 | -29.56 | 146 |
| 37 | Donchian 55/20 · 1h | breakout | 69.25 | -30.75 | 114 | 13.2 | -33.19 | -8.18 | -33.48 | 82 |
| 38 | Daily: Momentum burst | daily | 67.76 | -32.24 | 36 | 16.7 | -33.48 | -4.44 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 66.26 | -33.74 | 255 | 21.6 | -36.35 | -6.26 | -37.33 | 217 |
| 40 | Bollinger breakout · 1h | breakout | 64.44 | -35.56 | 255 | 25.1 | -32.90 | -8.13 | -34.18 | 196 |
| 41 | Hold BTC | benchmark | 63.20 | -36.80 | 6 | 0.0 | -39.02 | -4.40 | -51.56 | 1 |
| 42 | MACD zero-line · 1h | trend | 62.20 | -37.80 | 234 | 21.8 | -32.25 | -7.46 | -33.15 | 191 |
| 43 | RSI momentum · 1h | momentum | 61.94 | -38.06 | 237 | 17.3 | -40.72 | -8.15 | -41.08 | 192 |
| 44 | Stochastic reversion · 1h | reversion | 61.53 | -38.47 | 508 | 37.6 | -39.14 | -4.06 | -42.47 | 430 |
| 45 | Donchian 20/10 · 1h | breakout | 61.23 | -38.77 | 221 | 19.5 | -35.88 | -6.96 | -36.51 | 183 |
| 46 | EMA 20/50 cross · 1h | trend | 61.11 | -38.89 | 162 | 8.6 | -33.92 | -8.28 | -34.73 | 119 |
| 47 | OBV trend · 1h | momentum | 60.11 | -39.89 | 400 | 19.2 | -39.27 | -9.02 | -39.98 | 206 |
| 48 | Heikin-Ashi · 1h | trend | 59.90 | -40.10 | 684 | 25.1 | -42.42 | -7.28 | -44.42 | 607 |
| 49 | Triple EMA stack · 1h | trend | 59.01 | -40.99 | 209 | 14.4 | -38.47 | -9.22 | -39.04 | 154 |
| 50 | ROC + volume · 1h | momentum | 58.67 | -41.33 | 543 | 27.8 | -34.97 | -6.20 | -35.91 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 57.24 | -42.76 | 358 | 14.0 | -39.86 | -8.01 | -40.65 | 293 |
| 52 | MACD cross · 1h | trend | 55.16 | -44.84 | 578 | 22.1 | -51.52 | -8.26 | -56.18 | 500 |
| 53 | MFI reversion · 1h | reversion | 54.05 | -45.95 | 652 | 32.7 | -40.18 | -5.75 | -44.26 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.34 | -8.80 | -58.27 | 656 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.37 | -8.96 | -58.47 | 586 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -37.62 | -99.02 | 5372 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.20 | -29.86 | -83.27 | 1371 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.18 | -40.92 | -93.18 | 2338 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.68 | -26.10 | -90.90 | 1848 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.85 | -29.99 | -89.85 | 2180 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.05 | -25.10 | -86.05 | 1815 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.60 | -97.87 | 3333 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -42.37 | -96.04 | 3231 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.54 | -33.32 | -92.55 | 2163 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.26 | -28.73 | -79.26 | 1506 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -54.65 | -99.73 | 6191 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.80 | -32.37 | -92.80 | 2456 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.74 | -34.73 | -93.77 | 3016 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.57 | -99.78 | 5912 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.38 | -37.45 | -92.38 | 2134 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.28 | -18.62 | -50.35 | 658 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.14 | -22.64 | -81.14 | 1725 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.02 | -11.64 | -60.31 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -47.93 | -96.78 | 3077 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -25.95 | -2.98 | -36.34 | 199 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.24 | -6.97 | -50.26 | 493 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.90 | -99.20 | 5092 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.09 | -21.43 | -70.09 | 1202 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.99 | -38.34 | -93.99 | 2634 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -38.84 | -4.37 | -47.98 | 260 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.23 | -4.59 | -43.12 | 439 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.82 | -28.96 | -82.82 | 1586 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.80 | -99.75 | 6389 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.64 | -29.01 | -92.70 | 2497 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.44 | -20.96 | -85.61 | 2015 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -28.91 | -91.82 | 2111 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.31 | -47.22 | -98.33 | 3996 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.38 | -42.17 | -90.42 | 2202 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.52 | -27.41 | -66.52 | 764 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.70 | -19.46 | -68.06 | 1097 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.66 | -16.26 | -86.32 | 1794 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.19 | -47.16 | -98.21 | 4373 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.84 | -99.91 | 7992 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.59 | -5.42 | -48.58 | 270 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-09T20:00 | Volume breakout · 1h | sell | BTC-USD | 14.56 | -0.26 | exit signal |
| 2026-12-09T20:00 | OBV trend · 1h | buy | XRP-USD | 4.51 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | PLTR | 4.30 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | ETH-USD | 4.47 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | buy | BTC-USD | 4.45 | — | rebalance up |
| 2026-12-09T20:00 | OBV trend · 1h | sell | DOGE-USD | 7.41 | -0.12 | exit signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | XRP-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | SOL-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | ROC + volume · 1h | buy | ETH-USD | 4.52 | — | entry signal |
| 2026-12-09T20:00 | Heikin-Ashi · 1h | sell | BTC-USD | 14.99 | 0.01 | exit signal |
| 2026-12-09T20:00 | Ichimoku · 1h | sell | XRP-USD | 17.47 | -0.21 | exit signal |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | SQQQ | 8.35 | — | rebalance up |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | PLTR | 7.51 | — | rebalance up |
| 2026-12-09T20:00 | Parabolic SAR · 1h | buy | AMZN | 7.91 | — | rebalance up |
| 2026-12-09T20:00 | Parabolic SAR · 1h | sell | XRP-USD | 6.52 | 0.01 | exit signal |
| 2026-12-09T20:00 | Parabolic SAR · 1h | sell | SOL-USD | 10.42 | -0.10 | exit signal |
| 2026-12-09T20:00 | Parabolic SAR · 1h | sell | ETH-USD | 12.48 | 0.36 | exit signal |
| 2026-12-09T20:00 | Parabolic SAR · 1h | sell | BTC-USD | 12.48 | 0.54 | exit signal |
| 2026-12-09T19:40 | RSI momentum · 1h | buy | SQQQ | 3.10 | — | rebalance up |
| 2026-12-09T19:35 | Agent (aggressive) | buy | NVDA | 39.77 | — | following Z-score reversion |
| 2026-12-09T19:35 | Agent | buy | NVDA | 15.02 | — | following Z-score reversion |
| 2026-12-09T19:35 | MFI reversion · 1h | buy | SQQQ | 13.56 | — | entry |
| 2026-12-09T19:35 | MFI reversion · 1h | sell | ETHU | 13.33 | -0.31 | target is flat |
| 2026-12-09T19:30 | Donchian 20/10 · 1h | sell | AAPL | 6.81 | -0.11 | exit signal |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | XRP-USD | 3.23 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | SOL-USD | 3.23 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | ETH-USD | 3.19 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | COIN | 3.34 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | buy | BTC-USD | 3.16 | — | rebalance up |
| 2026-12-09T19:30 | RSI momentum · 1h | sell | META | 5.54 | -0.11 | exit signal |
| 2026-12-09T19:30 | RSI momentum · 1h | sell | AAPL | 5.62 | -0.09 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | SOXL | 3.16 | -0.17 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | AMZN | 3.28 | -0.05 | exit signal |
| 2026-12-09T19:30 | ROC + volume · 1h | sell | AMD | 3.27 | -0.06 | exit signal |
| 2026-12-09T19:30 | Trend pullback · 1h | buy | SQQQ | 21.86 | — | entry signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | buy | PLTR | 9.38 | — | rebalance up |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | buy | BTC-USD | 8.33 | — | rebalance up |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | SOXL | 4.54 | -0.15 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | NVDA | 3.99 | -0.07 | exit signal |
| 2026-12-09T19:30 | Heikin-Ashi · 1h | sell | MSTR | 3.74 | -0.11 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-11 20:00:05.000163+00:00 -> 2026-12-09 20:10:05.000163+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
