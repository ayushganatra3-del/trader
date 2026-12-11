# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-11T16:10:05.000163+00:00 · 93205 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.74 (-25.26%)

Closed trades 330, win rate 38.5%, fees £8.37, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 14.72 | -0.26 |
| UPRO | 15.05 | +0.09 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, NTZ 12%, BHVN 12%, TEAM 12%, SKYD 12%, CBIO 12%, LRN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-10)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 34.14 · VIX 26.23 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 5.9, PLTR 4.9, META 4.5, LABU 4.0, COIN 0.8, QQQ 0.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 21897 decisions in 2880 calls, $0.2854 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-11T16:10 | 8 / 18 / 5 | NANC 21%, AMD 14% |  |
| Breezy | 2026-12-11T16:10 | 0 / 29 / 2 | cash |  |
| Boozy | 2026-12-11T16:10 | 7 / 21 / 3 | BITX 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.63 | +7.37% | 13 |
| MACD zero-line | UPRO | 1.80 | +1.29% | 3 |
| Z-score reversion | SOXL | 1.77 | +11.00% | 6 |
| Squeeze breakout | AMD | 1.74 | +9.44% | 6 |
| ROC + volume | AMD | 1.70 | +9.46% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.46 | 14.46 | 0 | — | 8.96 | 2.97 | -5.82 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 111.34 | 11.35 | 48 | 41.7 | 5.41 | 1.10 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 102.41 | 2.41 | 267 | 32.6 | 10.80 | 3.41 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.15 | 2.15 | 0 | — | -0.44 | 0.01 | -6.60 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.69 | -3.31 | 0 | — | -3.70 | -0.61 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.53 | -5.47 | 77 | 48.1 | 1.14 | 0.36 | -13.09 | 74 |
| 12 | Hold SPY | benchmark | 94.35 | -5.65 | 0 | — | -9.01 | -2.20 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.39 | -7.61 | 210 | 32.4 | -6.57 | -7.50 | -7.21 | 47 |
| 14 | Agent (rotation) | meta | 90.99 | -9.01 | 326 | 33.1 | -2.28 | -0.53 | -8.83 | 235 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.87 | -10.13 | 0 | — | -13.31 | -2.72 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.51 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Opening range 30m | breakout | 87.35 | -12.65 | 578 | 35.1 | -1.19 | -0.24 | -10.11 | 503 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Trend pullback · 1h | trend | 86.08 | -13.93 | 131 | 22.1 | -7.45 | -6.18 | -8.44 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.63 | -18.69 | 18 |
| 24 | Agent (aggressive) | meta | 79.47 | -20.53 | 150 | 40.0 | -4.97 | -1.34 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 77.38 | -22.62 | 757 | 32.9 | -13.01 | -3.41 | -17.13 | 665 |
| 26 | VWAP reversion · 1h | reversion | 75.39 | -24.61 | 224 | 40.2 | -23.47 | -4.06 | -25.64 | 157 |
| 27 | Agent | meta | 74.74 | -25.26 | 330 | 38.5 | -21.02 | -4.46 | -23.45 | 221 |
| 28 | Connors RSI(2) · 1h | reversion | 72.75 | -27.25 | 280 | 39.6 | -17.15 | -6.97 | -18.07 | 74 |
| 29 | Parabolic SAR · 1h | trend | 72.66 | -27.34 | 273 | 30.0 | -26.07 | -5.46 | -27.33 | 187 |
| 30 | Volume breakout · 1h | breakout | 71.62 | -28.38 | 235 | 33.6 | -22.53 | -9.34 | -22.68 | 59 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.63 | -29.36 | 3 | 0.0 | -22.13 | -2.53 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.24 | -30.76 | 32 | 37.5 | -60.67 | -2.97 | -67.33 | 23 |
| 33 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.44 | -6.65 | -27.51 | 94 |
| 34 | Keltner breakout · 1h | breakout | 68.70 | -31.30 | 178 | 24.7 | -30.97 | -7.15 | -30.99 | 144 |
| 35 | Donchian 55/20 · 1h | breakout | 68.44 | -31.56 | 116 | 13.8 | -31.47 | -7.84 | -31.66 | 77 |
| 36 | ADX DI cross · 1h | trend | 67.81 | -32.19 | 331 | 21.1 | -41.20 | -7.04 | -41.67 | 301 |
| 37 | Daily: Momentum burst | daily | 64.78 | -35.22 | 39 | 15.4 | -37.11 | -5.06 | -37.23 | 31 |
| 38 | Supertrend · 1h | trend | 63.75 | -36.25 | 266 | 21.8 | -40.05 | -6.79 | -40.39 | 213 |
| 39 | Max aggression: 1-day momentum | meta | 63.27 | -36.73 | 41 | 26.8 | -63.39 | -4.13 | -63.76 | 36 |
| 40 | Bollinger breakout · 1h | breakout | 61.90 | -38.10 | 258 | 24.8 | -36.81 | -9.14 | -36.83 | 195 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.00 | -7.37 | -32.03 | 186 |
| 42 | RSI momentum · 1h | momentum | 61.08 | -38.92 | 243 | 16.9 | -39.89 | -8.03 | -40.13 | 182 |
| 43 | Stochastic reversion · 1h | reversion | 60.41 | -39.59 | 530 | 36.8 | -38.59 | -3.94 | -40.32 | 452 |
| 44 | Donchian 20/10 · 1h | breakout | 60.37 | -39.63 | 227 | 19.4 | -38.42 | -7.53 | -38.93 | 180 |
| 45 | EMA 20/50 cross · 1h | trend | 59.79 | -40.21 | 168 | 9.5 | -37.22 | -9.32 | -37.99 | 116 |
| 46 | Hold BTC | benchmark | 59.36 | -40.64 | 7 | 14.3 | -43.89 | -4.95 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 58.74 | -41.26 | 689 | 25.1 | -42.58 | -7.29 | -43.30 | 598 |
| 48 | OBV trend · 1h | momentum | 57.43 | -42.57 | 413 | 19.4 | -41.79 | -9.29 | -41.80 | 201 |
| 49 | ROC + volume · 1h | momentum | 56.90 | -43.10 | 557 | 27.1 | -40.39 | -7.20 | -40.52 | 316 |
| 50 | Triple EMA stack · 1h | trend | 56.78 | -43.22 | 217 | 14.3 | -39.32 | -9.00 | -39.48 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 55.59 | -44.41 | 368 | 13.9 | -40.89 | -8.33 | -40.92 | 288 |
| 52 | MFI reversion · 1h | reversion | 52.10 | -47.91 | 660 | 32.4 | -40.68 | -5.70 | -43.41 | 189 |
| 53 | MACD cross · 1h | trend | 51.76 | -48.24 | 598 | 22.2 | -54.66 | -8.59 | -55.09 | 495 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.07 | -9.84 | -61.69 | 682 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -57.38 | -9.29 | -57.98 | 591 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -37.71 | -99.07 | 5402 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.90 | -29.77 | -84.01 | 1379 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -40.98 | -93.22 | 2291 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.79 | -26.49 | -90.85 | 1865 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.71 | -30.16 | -89.74 | 2162 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.00 | -25.07 | -85.00 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.89 | -42.70 | -97.91 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.89 | -42.05 | -95.91 | 3180 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.49 | -33.18 | -92.51 | 2147 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.22 | -28.41 | -78.42 | 1473 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.30 | -99.75 | 6312 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.75 | -32.03 | -92.82 | 2433 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.34 | -33.90 | -93.36 | 2948 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.85 | -99.79 | 5907 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.54 | -37.08 | -92.59 | 2145 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.00 | -18.42 | -50.03 | 646 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.60 | -22.82 | -81.93 | 1755 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.75 | -11.13 | -59.77 | 1124 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.61 | -46.49 | -96.61 | 3019 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -24.18 | -2.86 | -33.12 | 200 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -50.37 | -7.61 | -51.16 | 496 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.74 | -99.25 | 5139 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.79 | -21.11 | -70.11 | 1194 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.18 | -37.54 | -94.22 | 2626 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.75 | -4.80 | -43.62 | 438 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.32 | -4.88 | -47.98 | 270 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.46 | -28.63 | -82.52 | 1555 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.17 | -99.77 | 6448 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.22 | -29.51 | -93.35 | 2561 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.45 | -21.35 | -86.67 | 2061 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.94 | -29.10 | -92.04 | 2157 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.43 | -47.78 | -98.45 | 4061 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.93 | -43.02 | -90.97 | 2238 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.49 | -65.81 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.81 | -19.91 | -67.97 | 1079 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.09 | -16.83 | -87.32 | 1865 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.34 | -46.31 | -98.37 | 4437 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.99 | -99.92 | 7940 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.75 | -5.34 | -44.92 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-11T16:00 | MACD cross · 1h | buy | BTC-USD | 8.33 | — | entry signal |
| 2026-12-11T16:00 | MACD cross · 1h | sell | SOXL | 2.69 | 0.03 | rebalance down |
| 2026-12-11T16:00 | MACD cross · 1h | sell | META | 2.60 | 0.01 | rebalance down |
| 2026-12-11T16:00 | MACD cross · 1h | sell | ETHU | 2.96 | 0.01 | rebalance down |
| 2026-12-11T15:50 | Agent (aggressive) | buy | UPRO | 39.80 | — | following MACD zero-line |
| 2026-12-11T15:50 | Agent | buy | UPRO | 14.96 | — | following MACD zero-line |
| 2026-12-11T15:45 | Day trade: Stocks in Play ORB | sell | META | 22.99 | -0.09 | target is flat |
| 2026-12-11T15:45 | MFI reversion · 1h | buy | NVDA | 3.43 | — | entry |
| 2026-12-11T15:45 | MFI reversion · 1h | buy | MSFT | 8.64 | — | entry |
| 2026-12-11T15:45 | MFI reversion · 1h | sell | SPY | 7.77 | 0.00 | target is flat |
| 2026-12-11T15:45 | MFI reversion · 1h | sell | BTC-USD | 4.30 | -0.02 | rebalance down |
| 2026-12-11T15:35 | Day trade: Stocks in Play ORB | buy | UPRO | 23.07 | — | entry |
| 2026-12-11T15:35 | Day trade: Stocks in Play ORB | buy | META | 23.07 | — | entry |
| 2026-12-11T15:35 | Opening range 30m | buy | UPRO | 7.23 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | TNA | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | TECL | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | SPY | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | SOXL | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | META | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | IWM | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | AMZN | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | buy | AMD | 7.25 | — | entry signal |
| 2026-12-11T15:35 | Opening range 30m | sell | TQQQ | 14.54 | 0.07 | rebalance down |
| 2026-12-11T15:35 | Opening range 30m | sell | QQQ | 14.47 | 0.01 | rebalance down |
| 2026-12-11T15:35 | Opening range 30m | sell | LABU | 14.41 | -0.05 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | buy | UPRO | 6.40 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | TNA | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | TECL | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | SPY | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | META | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | IWM | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | buy | AMZN | 6.42 | — | entry signal |
| 2026-12-11T15:35 | Opening range 15m | sell | TQQQ | 5.28 | 0.02 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | SOXL | 9.04 | 0.07 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | QQQ | 8.94 | 0.01 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | LABU | 12.69 | -0.04 | rebalance down |
| 2026-12-11T15:35 | Opening range 15m | sell | AMD | 8.97 | 0.11 | rebalance down |
| 2026-12-11T15:35 | Gap and go | buy | META | 25.52 | — | entry signal |
| 2026-12-11T15:30 | Day trade: Stocks in Play ORB | buy | TNA | 23.05 | — | entry |
| 2026-12-11T15:30 | Day trade: Noise-area momentum · TQQQ/SQQQ | buy | TQQQ | 109.56 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-13 16:10:05.000163+00:00 -> 2026-12-11 16:20:05.000163+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
